# Cursor Prompt Library — OpenTitan RTL → SystemC TLM

These are copy‑pasteable prompt templates tailored for building a **timing‑abstract SystemC TLM (LT)** model of OpenTitan in Cursor with GPT‑5. Use Composer for new files; use **Edit Selection** for minimal patches. Keep **temperature \~0.2** unless noted.

---

## 0) How to use (quick tips)

* **Pin** ground-truth files: `docs/ground_truth/tlul_mapping.md`, `comportable.md`, `address_map.md` in the right sidebar and @mention them in prompts.
* Prefer **tests first**. If behavior is unclear, have GPT create a **failing test** that documents the question.
* Enforce small patches: “**apply a minimal unified diff to only these files**.”
* Always ask for **build/run commands** and paste back errors for patch prompts.

---

## 1) Project guardrails (Composer)

**Goal:** Establish rules GPT must follow.

```
Update `.cursorrules` with the following:
- Modeling level: SystemC TLM-2.0 LT only; use b_transport(); delay=SC_ZERO_TIME.
- TL-UL ↔︎ TLM mapping is defined in @docs/ground_truth/tlul_mapping.md.
- All registers come from generator output; never hand-code offsets.
- Respect comportable semantics from @docs/ground_truth/comportable.md.
- New code must include: purpose comment, TODO for timing hooks, and unit tests in tests/gtests/.
- Editing policy: minimal diff; summarize the change; modify ≤2 files unless scaffolding + tests.
- If uncertain, write a failing test capturing the question.
```

---

## 2) Ground truth regeneration (Composer)

**When OpenTitan updates:**

```
Read `hw/top_earlgrey/data/top_earlgrey.hjson` and (if needed) `xbar_main.hjson`, then:
1) Regenerate `docs/ground_truth/address_map.md` by extracting [base,size) and instance names. Sort and ensure no overlaps.
2) Verify TL-UL constraints in `tlul_mapping.md` still hold; update only with explicit citations from upstream docs.
3) Refresh comportable rules in `comportable.md` if regtool adds new field policies. Append a short CHANGELOG with the source commit SHA.
Output: a single PR with updated docs + a small script note in tools/gen_map.py if needed.
```

---

## 3) Router scaffold w/ tests (Composer)

```
Create `src/tlul/router.hpp` and `src/tlul/router.cpp` implementing a TLM LT router:
- API: `add_target(uint64_t base, uint64_t size, tlm::tlm_target_socket<>& out)`
- b_transport: route by [base, base+size); on miss set GENERIC_ERROR_RESPONSE.
- Reject overlapping regions at add-time.
Add tests: `tests/gtests/test_router.cpp`
- Adds two adjacent regions → hits are routed correctly.
- Overlap rejected.
- Miss returns GENERIC_ERROR_RESPONSE without touching data.
Also add CMake targets and compile_commands instructions. Use @docs/ground_truth/address_map.md as reference.
```

---

## 4) TL-UL target shim + fuzz tests (Composer)

```
Create `src/tlul/tlul_target.hpp` that adapts TLM generic payload to a callback:
  `(addr, is_write, data, len, byte_en) -> tlm_response_status`.
- Map fields per @docs/ground_truth/tlul_mapping.md
- Validate size/align/mask; illegal → GENERIC_ERROR_RESPONSE.
Add `tests/gtests/test_tlul_target.cpp` with randomized byte-enable masks and partial writes/reads.
```

---

## 5) Reg generator MVP (Composer)

```
Implement `tools/gen_regs.py` that converts OpenTitan regtool JSON into C++:
- Output: `src/regs/<ip>_regs.hpp/.cpp`
- Implement policies: rw, ro, W1C, W0C, RW1S, shadowed (2-write commit), REGWEN gates.
- Emit a tiny YAML manifest per IP listing offsets/field policies for unit testing.
Add tests: `tests/gtests/test_reg_policies.cpp` that loads the manifest and verifies behaviors (esp. W1C + shadowed sequences).
Provide invocation examples and wire into CMake.
```

---

## 6) PLIC (rv\_plic) functional model (Composer)

```
Create `src/soc/plic.hpp/.cpp`:
- CSR model: priorities, enables, threshold, claim/complete.
- Level semantics: pending = (source && enabled), target IRQ if max(priority_enabled) > threshold.
- External API: `set_source_level(src_id, bool)`; outputs: `sc_out<bool> irq_cpu0`.
Add tests: `tests/gtests/test_plic.cpp` covering priority/threshold edge cases, claim/complete behavior, and source masking.
```

---

## 7) Alert handler stub (Composer)

```
Create `src/soc/alert_handler.hpp/.cpp`:
- CSRs for class config, esc timers, alert enable/status, ALERT_TEST.
- Functional: on alert input, set status; optionally raise IRQ; support class escalation counters without timing detail.
Add tests: `tests/gtests/test_alert_handler.cpp` verifying alert latching, test register, and IRQ generation.
```

---

## 8) UART IP wrapper (Composer)

```
Using generator output `src/regs/uart_regs.*`, implement `src/ips/uart.hpp/.cpp`:
- MMIO via tlul_tlm_target; TX/RX FIFO depth as constants; intr lines: tx_watermark, rx_watermark, rx_overflow.
- Implement watermark crossing -> set/clear INTR_STATE bits.
- Provide simple loopback mode for tests.
Add tests: `tests/gtests/test_uart.cpp` for FIFO thresholds, INTR_ENABLE gating, INTR_TEST behavior.
```

---

## 9) I2C or GPIO wrapper (Composer)

```
Pick one IP (i2c or gpio). Create `<ip>.hpp/.cpp` with:
- Register bank hookup, interrupt/alert outputs.
- Minimal functional behavior (e.g., GPIO input/output direction, debounced readback; I2C: basic controller state machine skeleton sufficient for register-level tests).
Add tests: watermarks/interrupt bits and a couple of functional checks.
```

---

## 10) Earl Grey subset top (Composer)

```
Create `src/soc/top_subset.hpp/.cpp`:
- Components: tlm_router, plic, chosen IP (uart), simple ibex-stub initiator that performs MMIO sequences.
- Build address map by loading a YAML produced by tools/gen_map.py.
- Wire IP interrupts into PLIC per the same YAML.
Add `tests/flows/test_smoke.cpp`: enable IRQs → program thresholds → perform MMIO → expect PLIC IRQ.
```

---

## 11) Trace oracle (Verilator) (Composer)

```
Add `tools/run_reftrace.sh` to build Verilated RTL for the chosen IP and run a canned CSR sequence, dumping CSV: (time, ip, reg, write/read, value, irq_state).
Create `src/util/trace_compare.cpp` to diff RTL vs TLM traces modulo time and assert equality of CSR/IRQ sequences.
Add `tests/flows/test_trace_compare.cpp` to execute both flows and compare.
```

---

## 12) Minimal-diff bugfix (Edit Selection)

```
Given the following failing test output (pasted below), apply a minimal unified diff to ONLY these files:
- src/tlul/router.cpp
- tests/gtests/test_router.cpp
Steps:
1) Briefly explain the root cause in 1-2 sentences.
2) Show a unified diff.
3) Re-run commands: <exact cmake/ctest commands>. Do not modify any other file.
```

---

## 13) API-level refactor (Composable, safe)

```
Refactor `tlul_tlm_target` to accept a struct `Access { uint64_t addr; bool write; std::span<uint8_t> data; std::span<uint8_t> byte_en; }`.
- Keep a legacy forwarding ctor for the old callback signature.
- Provide tests that the old API path still passes.
- Output: unified diffs for header + impl + tests only.
```

---

## 14) CI hardening (Composer)

```
Add GitHub Actions workflow `.github/workflows/ci.yml` that does:
- ubuntu-latest, apt: gcc-12, cmake, ninja, libsystemc-dev (or build from source if not found).
- Configure with -DCMAKE_BUILD_TYPE=RelWithDebInfo -DENABLE_WERROR=ON
- Run clang-format check, clang-tidy (using ./compile_commands.json), ctest -j2.
- Upload test logs on failure.
Include a local `scripts/format_check.sh` to fail if `clang-format -n` finds diffs.
```

---

## 15) Documentation & READMEs (Composer)

```
Write `README.md` sections:
- Overview: goal, modeling level, supported IPs.
- Build: prerequisites, CMake instructions, how to point to SystemC.
- Regeneration: how to run tools/gen_regs.py and tools/gen_map.py.
- Testing: running unit tests and trace comparison.
- Limitations: no timing, partial functional behaviors.
```

---

## 16) Code review helper (Edit Selection)

```
Act as a reviewer. For the selected diff:
- List correctness risks (bullet points).
- Identify missing tests and propose concrete test names.
- Suggest 3 specific improvements with code snippets (≤10 lines each).
Keep response under 200 lines.
```

---

## 17) Error-driven patch loop (Edit Selection)

```
Here are compiler/linker errors from the last build (pasted). Propose:
1) The smallest possible patch (unified diff) to make it compile.
2) A quick test to guarantee this doesn’t regress.
Do not change public APIs unless absolutely necessary.
```

---

## 18) Mechanical transform with safety rails (Composer)

```
Across `src/**.{hpp,cpp}`, replace raw pointers in public headers with `std::span` where possible.
- Show a file list first and ask for confirmation.
- Limit the first patch to 2 files; include tests.
- Provide a follow-up plan for the remaining files.
```

---

## 19) Design RFC prompt (Composer)

```
Write a short RFC (≤2 pages) proposing a SidebandNet using `tlm::tlm_analysis_port<T>` for interrupts/alerts/gpio.
- Include: motivation, API sketch, example wiring in top_subset, pros/cons vs sc_signal<bool>.
- Output: markdown + a 100-line PoC in `src/soc/sideband.hpp/.cpp` with one test.
```

---

## 20) Commit message & PR body generator (Composer)

```
Generate a conventional commit message and PR body for the current changes:
- Scope: tlul, regs, plic, uart, top_subset (pick relevant ones).
- Include: rationale, testing, risks, follow-ups.
- Keep subject ≤72 chars; wrap body at 100 cols.
```

---

## 21) Korean/English toggle (any)

```
모든 설명은 한국어로, 코드/식별자는 영어로 유지해줘. 주석은 핵심 문장만.
```

---

## 22) “Don’t guess” safety net (prepend to any prompt)

```
If any required behavior/detail is unclear from the pinned ground-truth docs, STOP and:
1) Produce a failing unit test describing the ambiguity.
2) Add a TODO in the code with a link to the test.
3) List exactly which upstream doc sections are needed to resolve it.
```

---

## 23) Re-run & summarize (any)

```
After you generate/patch code, print:
- Exact build commands
- Exact test commands
- Expected key outputs (pass/fail counts)
- Next 3 recommended steps
```

---

Use these as building blocks. Duplicate a block and customize filenames/IP names as you go. Keep prompts short, attach the pinned docs, and iterate with minimal diffs.
