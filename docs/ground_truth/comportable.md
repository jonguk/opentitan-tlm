
---

### `docs/ground_truth/comportable.md`
```md
# Comportable IP: rules we model in TLM

**Goal:** Implement register and side-band behavior exactly as defined by OpenTitan’s **Comportability** spec and `regtool` outputs, without micro-architectural timing.

## What “Comportable” means here
A Comportable IP exposes a standard TL-UL device interface and a register block described in **HJSON** that `regtool.py` uses to generate RTL/UVM/docs/JSON. Our TLM register models must be generated from that same HJSON (via JSON). :contentReference[oaicite:7]{index=7}

### Register semantics (must implement)
- **Shadowed registers:** update only if **two identical writes** occur back-to-back (same value). Mismatched pairs raise the IP’s **update error** (often a recoverable alert/status bit). Many testplans codify this behavior. :contentReference[oaicite:8]{index=8}
- **REGWEN (write-enable) locks:** a `*_REGWEN` bit gates writes to protected CSRs (often `rw0c`: write-one-to-clear lock). When cleared, subsequent writes to the protected region are blocked until reset or re-enabled. :contentReference[oaicite:9]{index=9}
- **W1C / W0C / RW1S etc.:** implement exactly per field attributes in the generated CSR tables. Do **not** invent side-effects beyond the spec. (The auto-generated register docs list them.) :contentReference[oaicite:10]{index=10}
- **INTR_* registers:** standard `INTR_STATE/INTR_ENABLE/INTR_TEST` pattern; drive per-IP IRQ outputs accordingly. (Each IP doc enumerates interrupts.) :contentReference[oaicite:11]{index=11}

### Interrupts & Alerts
- **PLIC (rv_plic):** A target sees an interrupt only if **source priority > target threshold**; supports claim/complete. We model the level semantics functionally; no timing. :contentReference[oaicite:12]{index=12}
- **Alert Handler:** Collects alerts from IPs, classifies them, can issue IRQ and escalate. We model configuration CSRs + escalation and maintain class state functionally. :contentReference[oaicite:13]{index=13}
- Many IPs expose **fatal_fault / recoverable** alerts; there’s also **ALERT_TEST** CSRs to exercise paths; keep these functional. :contentReference[oaicite:14]{index=14}

### Integrity & security knobs (functional)
End-to-end bus integrity is enforced at multiple IPs (Flash, SRAM, UART, GPIO, OTP, etc.). Model the **software-visible effects** (status bits, alerts) when integrity fails; don’t simulate encoders/decoders in detail. :contentReference[oaicite:15]{index=15}

## TLM Implementation stance
- **All register offsets/fields** come from `regtool` JSON → our generator; we never hand-code addresses.
- **Side-bands** (IRQ/alert/IO) are `sc_signal<bool>` or analysis ports; level semantics unless the IP spec states edge. (GPIO notes level interrupts to CPU per spec.) :contentReference[oaicite:16]{index=16}

**References:** Comportability spec; regtool docs; PLIC/Alert Handler specs. :contentReference[oaicite:17]{index=17}
