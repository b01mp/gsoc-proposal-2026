## Task 1 - Pipelined Counter with VIZ

A 4-bit binary counter implemented in TL-Verilog across 2 pipeline stages,
with a custom viz_js visualization showing the count as a binary LED display.

**Makerchip link:** https://www.makerchip.com/v106/ide/~0gJflhB1/p-0k5hn6

### What this demonstrates
- `|pipeline @1 @2` — TL-Verilog pipeline notation
- `>>1$count` — implicit flip-flop inference (no always_ff needed)  
- `\viz_js` — custom canvas visualization reading live simulation signals
- Signal path syntax for reading values: `'/scope|pipe/signal'.asInt()`

### Verilog equivalent would require
- explicit `always_ff @(posedge clk)` block
- manual staging wires (`count_stage1`, `count_stage2`)
- ~3x more lines of code


## Task-2 - Recreate a Basic Virtual FPGA Lab board segment in VIZ from scratch
This project demonstrates a TL-Verilog-based implementation of a virtual FPGA board using Makerchip, aimed at showcasing my proficiency with TL-Verilog and VIZ. The design models common board peripherals such as LEDs, RGB LEDs, and pushbuttons, driven by simple hardware logic like counters. Custom `\viz_js` is used to create an interactive and visual representation of the board. The focus is on combining hardware design with visualization to improve understanding of digital systems. In parallel, a local implementation is ongoing using the Virtual FPGA Lab project: https://github.com/os-fpga/Virtual-FPGA-Lab.
https://www.makerchip.com/v106/ide/~0gJflhB1/p-0y8hN3