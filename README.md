# 4-bit-Processor-Design-and-Simulation
A simple 4-bit processor designed using Verilog HDL to demonstrate basic CPU architecture and instruction execution. The processor includes an ALU, Register File, Control Unit, and Instruction Memory, and supports basic operations such as LOAD, ADD, SUB, AND, OR, and HALT. The design is simulated using Icarus Verilog and analyzed with GTKWave.
# Design and Simulation of a 4-bit Processor

## Overview

This project presents the design and simulation of a simple 4-bit processor using Verilog HDL. The processor demonstrates the basic architecture of a CPU by integrating an Arithmetic Logic Unit (ALU), Register File, Control Unit, and Instruction Memory. The objective is to understand the instruction execution cycle and processor architecture through simulation.

---

## Objectives

- Design a simple 4-bit processor.
- Implement a custom instruction set.
- Simulate processor operations.
- Study the Fetch–Decode–Execute cycle.
- Understand processor architecture using Verilog HDL.

---

## Processor Components

- Arithmetic Logic Unit (ALU)
- Register File
- Control Unit
- Instruction Memory
- Program Counter
- Data Path

---

## Instruction Set

| Opcode | Operation |
|---------|-----------|
|0000|LOAD|
|0001|ADD|
|0010|SUB|
|0011|AND|
|0100|OR|
|1111|HALT|

---

## ALU Operations

- Addition
- Subtraction
- Bitwise AND
- Bitwise OR

---

## Processor Workflow

1. Fetch instruction
2. Decode instruction
3. Execute operation
4. Update register values
5. Repeat until HALT

---

## Tools Used

- Verilog HDL
- Icarus Verilog
- GTKWave
- GitHub

---

## Project Structure

```
Documents/
Images/
Screenshots/
Verilog/
README.md
```

---

## Future Improvements

- Increase processor size to 8-bit.
- Add multiplication and division.
- Implement branching instructions.
- Add RAM support.
- Introduce pipelining.

---

## Author

Ruhi Ranjit

ECE Engineering Student
