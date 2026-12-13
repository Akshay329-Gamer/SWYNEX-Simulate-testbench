# SWYNEX Task 03: Simulate Testbench

This repository contains my Verilog testbench, synthesizable RTL reference, Icarus Verilog simulation log, GTKWave waveform setup, validation results, and untouched practice input files for **Task 03 (*Simulate Testbench*)**.

## Files Included

* `practice-data.csv`, `data-dictionary.csv`, `validation-template.csv` — Original supplied practice files (kept untouched).
* `controller_logic.v` — Synthesizable digital controller logic module (`controller_logic`).
* `controller_logic_tb.v` — Testbench simulating all 16 practice cases (`T01`–`T16`) and synthetic edge cases (`T17`, `T18_SYN`).
* `third.txt` — Terminal simulation log generated using `iverilog` and `vvp`.
* `wave.vcd` / GTKWave screenshot — Waveform dump and visual verification of clock, reset, enable, inputs, and `out`.
* `validation_results.ods` — Completed validation workbook recording expected vs. observed outputs and pass/fail evidence.

## Tools & Reproduction Steps

* **OS:** Zorin OS (Linux)
* **Tools:** Icarus Verilog (`iverilog`, `vvp`) and `gtkwave`
* **Commands run:**
  ```bash
  iverilog -o third.out controller_logic.v controller_logic_tb.v
  vvp third.out | tee third.txt
  gtkwave wave.vcd
  ```

## Logic, Assumptions & Synthetic Cases

* **Port Mapping:** `controller_logic(clk, a, b, e, out, r)` where `r` is active-high synchronous reset, `e` is enable, `a` is `input_a`, and `b` is `input_b`.
* **Clock & Reset Behavior:** Triggered on `posedge clk` (testbench clock period = `6 ns`, `always #3 clk = ~clk;`). When `r == 1'b1`, `out <= 1'b0`; when `r == 1'b0`, `out <= (~r) & e & a & b`.
* **Practice Cases (`T01`–`T16`):** Simulated all 16 rows from `practice-data.csv` and verified expected vs. observed outputs (`T08` produces `1`; the remaining 15 rows produce `0`).
* **Missing / Unknown Input (`T17` — Synthetic):** Applied `b = 1'bx` with `r = 0, e = 1, a = 1` and confirmed `out` propagates as `x` rather than silently defaulting to `0`.
* **Constraint Violation (`T18_SYN` — Synthetic):** Documented non-binary domain violation (`input_a = 2`, outside `{0, 1}`) to verify strict 1-bit domain enforcement.

