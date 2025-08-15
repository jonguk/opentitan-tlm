# TL-UL → SystemC TLM (LT) Mapping

**Goal:** Represent OpenTitan TL-UL bus transactions as **TLM-2.0 LT** `b_transport()` calls with functional accuracy and zero timing.

## TL-UL contract (what we model)
- **Single request/response per cycle; no bursts.** TL-UL assumes one read/write request and one response per cycle; it does **not** define burst transactions. We map each TL-UL transaction to one `b_transport()` call. :contentReference[oaicite:0]{index=0}
- **Channels:** A (request) and D (response) only. Use these as conceptual source/target of the single TLM transaction. The protocol checker documents A/D signal roles. :contentReference[oaicite:1]{index=1}

## Field mapping (TL-UL → TLM Generic Payload)
| TL-UL signal | Meaning | TLM GP field / handling |
|---|---|---|
| `a_address` | byte address | `gp.set_address(addr)` |
| `a_opcode` | Get/Put | `gp.set_command(TLM_READ/WRITE)` |
| `a_size` | transfer size = `2^a_size` bytes | Validate `gp.get_data_length()` against allowed sizes; error if illegal. :contentReference[oaicite:2]{index=2} |
| `a_mask` | byte strobes | `gp.set_byte_enable_ptr(mask)` + `gp.set_byte_enable_length(len)` |
| `a_data` | write data | `gp.get_data_ptr()` (on writes) |
| `d_data` | read data | `gp.get_data_ptr()` (on reads) |
| `d_error` | error/illegal access | `gp.set_response_status(TLM_GENERIC_ERROR_RESPONSE)` |

### Alignment & legality
Check size/align and byte-enable legality like the TL-UL protocol checker; if violated, set `GENERIC_ERROR_RESPONSE`. (See checker for per-signal constraints.) :contentReference[oaicite:3]{index=3}

## Integrity (functional handling)
OpenTitan employs end-to-end bus **integrity** on many paths (e.g., Flash, SRAM, UART/GPIO). In TLM, model integrity as a **payload extension** (metadata) and functional checks; **do not** add timing. :contentReference[oaicite:4]{index=4}

```cpp
// Example: attach integrity meta without timing
struct tlul_intg_ext : tlm::tlm_extension<tlul_intg_ext> {
  uint32_t sig = 0; // e.g., integrity bits or computed tag
  tlm::tlm_extension_base* clone() const override { return new tlul_intg_ext(*this); }
  void copy_from(tlm::tlm_extension_base const& ext) override { sig = static_cast<tlul_intg_ext const&>(ext).sig; }
};
```
## Loosely-Timed policy (project-wide)
- Use LT only (b_transport()), set delay = SC_ZERO_TIME, one GP per MMIO. 
- No bursts or streaming phases.
- Byte-enables must mask both reads and writes exactly.
## Must-hold invariants (checked in unit tests)
- Legal access ⇒ OK_RESPONSE; illegal size/align/mask ⇒ GENERIC_ERROR_RESPONSE.
- Partial writes respect a_mask; untouched bytes remain unchanged.
- One transaction ↔ one b_transport(); no hidden retries.
**References:** TL-UL spec; protocol checker listing A/D constraints.

