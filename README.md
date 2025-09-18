# Simplified DLX CPU – FPGA Implementation

This project implements a **simplified DLX microprocessor** in **Verilog** on a Xilinx Spartan-6 RESA FPGA board.  
It covers the full design flow—RTL architecture, finite-state machine (FSM) control, simulation, timing optimization and on-board verification.

---

## ✨ Highlights
- **Complete DLX pipeline** with instruction fetch, decode, execute, memory access and write-back.
- **Custom control FSM** designed in Moore style and optimized with **Gray-code state encoding** to reduce switching and critical path delay.
- **85 → 86.4 MHz** timing closure achieved after optimization (requirement: ≥ 60 MHz).
- Full set of **DLX instructions** tested, including arithmetic (ADD, SUB, XOR, OR), immediate ops (ADDI, SLTI, SGEI, etc.), branches (BEQZ, BNEZ), jumps (JALR, JR), load/store and HALT.

---

## 🛠 Design Overview
- **Datapath Modules:** ALU with conditional-sum adder and comparator, GPR file, instruction register, sign extender, barrel shifter, and multiplexers.
- **Control Path:** Verilog Control block drives the DLX FSM and the external **Memory Access Controller (MAC)**.
- **Verification:**  
  * RTL simulation in I/O-SIMUL with test vectors for ALU, TESTI, LOAD, STORE, JALR and BTAKEN paths.  
  * Step-by-step state transitions observed for every instruction.

---

## 📈 Timing Optimization
- Critical-path analysis and Gray-coded FSM state assignment shortened routing delays.
- Achieved **86.4 MHz** maximum clock frequency with all constraints met.

---

## ▶️ Testing & Results
- Comprehensive test program loaded to RESA memory validated every instruction:
  * Arithmetic: ADD, SUB, XOR, OR
  * Immediate ops: ADDI, SLTI, SGEI, SEQI, SNEI, SLEI
  * Branch & jump: BEQZ, BNEZ, JALR, JR
  * Load/Store: LW, SW
  * HALT and NOP
- Waveforms and state traces confirm correct control-signal behavior and data-path operation.

---

## 📂 Repository Contents
- `handout_7.pdf` – Full project report with schematics, simulation waveforms and timing analysis.

---

**Authors:** Emad Mazzawi & Zien Nassar – Tel-Aviv University  
*Course: Computer Structure Lab – DLX Processor Implementation*
