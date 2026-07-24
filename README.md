# FIFO_Synchronous

## Overview

This project demonstrates the design and verification of a synchronous FIFO (First-In-First-Out) memory using Verilog HDL and SystemVerilog. The FIFO stores incoming data and retrieves it in the same order, ensuring data integrity during communication between digital systems.

## Objectives

- Design a FIFO using Verilog HDL
- Implement write and read operations
- Generate Full and Empty status flags to prevent overflow and underflow
- Verify the FIFO functionality using a Verilog testbench
- Analyze waveforms and simulation results in Vivado

  ## Tools Used

- Vivado 2020.1
- Verilog HDL
- SystemVerilog
- XSim Simulator

## FIFO Operation

### SCENARIO 1

```text
15write_data data_in = 1
35write_data data_in = 10
55write_data data_in = 100
85read_data data_out = 1
105read_data data_out = 10
125read_data data_out = 100
125
```
### SCENARIO 2

```text
135write_data data_in = 1
165read_data data_out = 1
175write_data data_in = 2
205read_data data_out = 2
215write_data data_in = 4
245read_data data_out = 4
255write_data data_in = 8
285read_data data_out = 8
295write_data data_in = 16
325read_data data_out = 16
335write_data data_in = 32
365read_data data_out = 32
375write_data data_in = 64
405read_data data_out = 64
415write_data data_in = 128
445read_data data_out = 128
445
```
### SCENARIO 3

```text
455write_data data_in = 1
475write_data data_in = 2
515write_data data_in = 8
535write_data data_in = 16
555write_data data_in = 32
575write_data data_in = 64
595write_data data_in = 128
615write_data data_in = 256
645read_data data_out = 1
665read_data data_out = 2
685read_data data_out = 4
705read_data data_out = 8
725read_data data_out = 16
745read_data data_out = 32
765read_data data_out = 64
785read_data data_out = 128
```
```text
=== Verification Completed ===
```

## Verification Flow

1. RTL Desig
2. Testbench Development
3. Apply Test Stimulus
4. Simulation
5. Functional Verification

## Key Learning Outcomes

- FIFO Architecture
- Verilog RTL Design
- SystemVerilog Testbench Development
- Functional Verification
- Simulation and Debugging
- Waveform Analysis

  
## Author

**Chandrasekhar Kanike**

B.Tech Electronics & Communication Engineering (ECE)
