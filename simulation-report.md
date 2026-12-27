# SWYNEX VLSI Design Internship - Task 04: Simulation Report

## 1. Project Context
* **Module (DUT):** `digital_controller.v` (from Task 02)
* **Testbench:** `tb_digital_controller.v` (from Task 03)
* **Simulator & Viewer:** Icarus Verilog (via EDA Playground) and EPWave
* **Dataset:** `practice-data.csv` (16 synthetic truth-table records, 6 fields)

## 2. Waveform Analysis
Based on the captured EPWave waveform (`waveform.png`) and console output (`simulation-log.txt` / `console-log.png`):
* **Clock (`clk`):** Square wave running at a 10 ns period (5 ns low, 5 ns high).
* **Initialization (`0 ns – 5 ns`):** `out` appears as `X` (red) before the first rising clock edge because it is an uninitialized register (`reg`). Once the first `posedge clk` arrives, `out` transitions cleanly to `0`.
* **Exhaustive Truth Table (`T01`–`T16`):** `pass_count[31:0]` increments sequentially from `0` to `16`, while `fail_count[31:0]` remains `0` throughout the entire simulation.
* **Normal Active Case (`T08`):** With `reset=0`, `enable=1`, `input_a=1`, and `input_b=1`, `out` transitions HIGH (`1`) right after `posedge clk`.
* **Reset Override (`T09`–`T16`):** Whenever `reset=1`, `out` is forced LOW (`0`) on the rising clock edge—including `T16`, where `enable`, `input_a`, and `input_b` are all `1`.
* **Missing-Input Edge Case (`~155 ns` onward):** Deliberately driving `input_a = 1'bx` with `reset=0`, `enable=1`, and `input_b=1` propagates `X` (red) to `out` instead of silently defaulting to `0`.

![EPWave Simulation Waveform](waveform.png)

## 3. Timing Assumptions
Because `practice-data.csv` only specifies logical input/output relationships without physical constraints, the following functional simulation assumptions were used:
* **Timescale:** `` `timescale 1ns/1ps ``
* **Clock Period:** `10 ns` (100 MHz nominal functional clock), generated via `always #5 clk = ~clk`.
* **Sampling Delay:** Testbench checks `out` at `#1` (1 ns) after `posedge clk` to allow the registered output to settle in RTL simulation.
* **Input Drive:** Testbench inputs are changed synchronously between clock edges before the next `posedge clk`.

## 4. Limitations (No Physical Signoff)
* **Behavioral/RTL Only:** This is strictly a functional simulation. It does **not** constitute physical signoff, Static Timing Analysis (STA), or post-route verification.
* **No Gate/Wire Delays:** Propagation delays, clock skew, setup/hold violations, and parasitics are not modeled.
* **Synthetic Data:** All 16 truth-table rows and the `EDGE_MISSING` unknown-input test are synthetic practice data.
* **Single Clock Domain:** No clock domain crossing (CDC), reset synchronization, or power/area metrics are analyzed here.

## 5. Validation Summary
| Test ID | Type | Input Case | Expected Result | Observed Result | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| V01 | Normal case (`T08`) | `rst=0, en=1, a=1, b=1` | `out=1` after `posedge clk` | `out=1` after `posedge clk` | PASS |
| V02 | Reset override (`T16`) | `rst=1, en=1, a=1, b=1` | `out=0` after `posedge clk` | `out=0` after `posedge clk` | PASS |
| V03 | Exhaustive (`T01`–`T16`) | All 16 combinations | Matches `(~rst) & en & a & b` | `16 PASSED, 0 FAILED` | PASS |
| V04 | Missing input (`EDGE_MISSING`) | `rst=0, en=1, a=1'bx, b=1` | `X` propagates to `out` | `out=x` observed | PASS |