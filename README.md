# Hi, I'm Sri Sai Madhava Yadugani

I design digital hardware in Verilog and verify it in simulation and on FPGAs. My projects range from routing packets through three FIFOs to studying how SRAM cells behave as the supply voltage drops.

I'm pursuing an M.S. in Computer Engineering at Colorado State University, where I help students debug circuits in the digital logic lab. Before graduate school, I spent over two years at Cognizant developing and debugging software for Thermo Fisher Scientific.

I'm looking for **full-time RTL design, design verification, and FPGA engineering roles**. I'm based in Fort Collins, Colorado, and open to relocation anywhere in the U.S.

[LinkedIn](https://www.linkedin.com/in/srisaimadhava/) · [Email](mailto:srisaimadhava@gmail.com)

## Featured project · 1×3 packet router

I designed and synthesized a Verilog router in Intel Quartus Prime. A 2-bit destination field selects one of three output FIFOs, and a 6-bit field specifies the payload length. A finite state machine coordinates header capture, FIFO flow control, and parity checking.

To test the error path, I debugged the top-level testbench and checked packet delivery on all three outputs. The error signal stayed low for valid packets. When I injected a packet with incorrect parity, the router asserted the error signal.

## More hardware projects

| Project | What I built or tested |
| --- | --- |
| **8-bit pipelined ALU** | Designed and simulated the ALU in Cadence, then inspected waveforms to check timing across pipeline stages. |
| **Low-voltage SRAM** | Varied supply voltage and transistor sizing to study read and write stability, static noise margin, and power consumption. |
| **FPGA validation** | Checked ALU outputs and state transitions for a six-state traffic-light controller on a DE10-Lite board with an Intel MAX 10 FPGA. |
| **8×8 LED matrix** | Built a Verilog controller that scans rows and cycles through seven animation frames stored in ROM. |
| **CMOS arithmetic circuits** | Designed transistor-level adder and subtractor circuits in Cadence and measured their area and response time. |

## Tools and skills

- **RTL design** · Verilog HDL, finite state machines, FIFOs, counters, pipelined datapaths
- **Verification** · Testbench stimulus, functional simulation, waveform debugging, error injection, FPGA validation
- **Tools and hardware** · Intel Quartus Prime, Cadence, DE10-Lite, Raspberry Pi, Arduino
- **Programming** · Python, C, C++, MATLAB
