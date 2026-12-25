# Task 03 – Digital Controller Testbench Simulation

**VLSI Design Internship | Swynex Technologies | Curriculum V2**

## Project Overview
This project focuses on simulating testbench cases for a fictional digital controller and comparing the **expected output** with the **observed simulation output**. The supplied inputs are practice data only and do not represent a real client engagement.

## Objective
Develop and run a testbench, validate controller behaviour across representative input conditions, and document the results with reproducible evidence.

## Input Data
The task defines six fields:

| Field | Description |
|---|---|
| `case_id` | Synthetic test-case identifier; preserve as text |
| `reset` | Reset input (fictional practice value) |
| `enable` | Enable input (fictional practice value) |
| `input_a` | Input A (fictional practice value) |
| `input_b` | Input B (fictional practice value) |
| `expected_output` | Reference output for comparison |

The learning guide describes the practice input as **16 records with 6 fields**. The data dictionary is used to interpret the fields, and `validation-template.csv` is used to record test results.

## Validation Plan
At least three scenarios are required. Record the expected value, observed value, pass/fail result, and supporting evidence after simulation.

| Test ID | Scenario | Expected | Observed | Status |
|---|---|---|---|---|
| T01 | Normal input | To be recorded | To be recorded | Pending |
| T02 | Missing or empty input | To be recorded | To be recorded | Pending |
| T03 | Constraint violation | To be recorded | To be recorded | Pending |

> **Note:** Results are intentionally marked *Pending* until supported by actual simulation output. Do not mark a test as passed without evidence.

## Workflow
1. Review the supplied practice input and data dictionary; retain the original input unchanged.
2. Start from the preceding task output. If it is unavailable, reconstruct and document a small baseline from the supplied input.
3. Create and run the testbench using the selected simulation tool.
4. Compare expected and observed outputs for normal, missing/empty-input, and constraint-violation cases.
5. Complete `validation-template.csv` and attach readable waveform screenshots or simulation logs.
6. Document any synthetic examples, assumptions, input changes, and limitations.

## Tools & Reproducibility
**Simulation tool:** [Add the tool and version used]  
**Design / testbench files:** [Add filenames]  
**Run instructions:** [Add the exact steps or command used to reproduce the simulation]

Keep the original input, working files, output results, and validation evidence clearly identifiable in this repository.

## Limitations & Data Safety
This is a simulated learning exercise using synthetic or licensed data only. Results depend on the supplied practice inputs and documented assumptions. No real accounts, production systems, credentials, personal information, or confidential records are used.

---
**Deliverable:** Testbench, validation results, evidence, and this README.
