# SWYNEX VLSI Design Internship - Task 04: Document Timing and Results

## Overview
This repository contains my work for Task 04 of the SWYNEX VLSI Design Internship. Building on the RTL module from Task 02 (`digital_controller.v`) and the self-checking testbench from Task 03 (`tb_digital_controller.v`), this submission provides a complete **Simulation Report** documenting waveforms, timing assumptions, validation evidence, and limitations without claiming physical signoff.

## Tools & Workflow
* **Simulator:** Icarus Verilog (via EDA Playground)
* **Waveform Viewer:** EPWave (`waveform.png`)
* **Steps:**
  1. Reused verified Task 02 RTL (`digital_controller.v`), Task 03 testbench (`tb_digital_controller.v`), and captured evidence (`simulation-log.txt`, `waveform.png`, `console-log.png`).
  2. Documented signal transitions, `X`-propagation behavior, and functional timing assumptions in `simulation-report.md`.
  3. Recorded expected vs. observed validation evidence in `validation-results.csv`.

## Key Files
* `simulation-report.md` — **Primary deliverable:** full waveform analysis, timing assumptions, and limitations.
* `digital_controller.v` — Synthesizable RTL module (DUT) from Task 02.
* `tb_digital_controller.v` — Self-checking Verilog testbench from Task 03.
* `waveform.png` — EPWave simulation waveform screenshot.
* `console-log.png` — EDA Playground console screenshot (`16 PASSED, 0 FAILED`).
* `simulation-log.txt` — Text copy of the simulation console log.
* `practice-data.csv` — Original 16-row synthetic input dataset.
* `data-dictionary.csv` — Field definitions for the dataset.
* `validation-template.csv` — Original validation template provided for the task.
* `validation-results.csv` — Completed validation results with evidence references.

## Note on Limitations
All simulations are functional RTL runs on synthetic practice data. No post-synthesis timing, Static Timing Analysis (STA), or physical signoff is performed or claimed.