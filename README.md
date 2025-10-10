# 32-bit-Pipelined-MIPS-Processor
This project is a fully functional 32 bit 5-stage pipelined MIPS processor implemented in Model Sim, designed to simulate instruction-level parallelism using classical RISC pipeline architecture.
## Project Structure
- README.md # Project documentation

├── mips_cpu.v # Top-level module

├── alu.v # ALU implementation

├── alu_control.v # ALU control logic

├── adder.v # Simple adder for PC + 4

├── control.v # Main control unit

├── data_mem.v # Data memory module

├── forwarding_unit.v # Forwarding logic

├── hazard_unit.v # Hazard detection logic

├── id_ex.v # ID/EX pipeline register

├── if_id.v # IF/ID pipeline register

├── ex_mem.v # EX/MEM pipeline register

├── mem_wb.v # MEM/WB pipeline register

├── instr_mem.v # Instruction memory

├── reg_file.v # Register file

├── pc.v # Program counter

├── sign_extend.v # Sign extension unit
