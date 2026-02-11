This repository contains a Verilog implementation of a 32-bit RISC-V (RV32I) processor featuring a classic 5-stage pipeline. The design focuses on efficient instruction throughput while handling common architectural challenges like data and control hazards.

​🏗️ Architecture
​The processor follows the standard Harvard architecture with separate instruction and data memory interfaces. The pipeline stages are:
​IF (Instruction Fetch): Includes the Program Counter (PC) and instruction memory interface.
​ID (Instruction Decode): Decodes instructions, reads the Register File, and generates control signals.
​EX (Execute): Performs arithmetic and logic operations using the ALU and calculates branch targets.
​MEM (Memory Access): Handles Load/Store operations from/to data memory.
​WB (Write Back): Updates the Register File with the final result.


​⚡ Key Features
​Instruction Set: Supports the base integer (RV32I) instruction set.
​Hazard Detection & Resolution: * Forwarding Unit: Resolves Data Hazards (RAW) by routing results directly to the ALU.
​Stall Logic: Implements hardware interlocking for Load-Use dependencies.
​Control Hazard Handling: Flushes the pipeline on successful branch/jump execution.
​Modular Design: RTL is written in a clean, modular fashion to allow for easy extension (e.g., adding M-extension for Multiply/Divide).

​🛠️ Tools Used
​HDL: Verilog
​Simulation: [Vivado].
