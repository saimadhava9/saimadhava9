# Hi, I'm Sri Sai Madhava Yadugani

I design digital hardware in System Verilog, build self-checking testbenches in SystemVerilog, and validate designs on FPGAs. My projects range from routing packets through three FIFOs to studying how SRAM cells behave as the supply voltage drops.

I'm pursuing an M.S. in Computer Engineering at Colorado State University, where I help students debug circuits in the digital logic lab. Before graduate school, I spent over two years at Cognizant developing and debugging software for Thermo Fisher Scientific.

I'm looking for **full-time RTL design, design verification, and FPGA engineering roles**. I'm based in Fort Collins, Colorado, and open to relocation anywhere in the U.S.

[LinkedIn](https://www.linkedin.com/in/srisaimadhava/)

## Featured project · 1×3 packet router

I designed a Verilog router that uses a 2-bit destination field to select one of three 16-entry FIFOs. The remaining six header bits specify the payload length. A finite state machine controls packet reception, FIFO writes, and parity checking.

I wrote 11 directed tests to check routing to all three outputs, invalid destinations, and recovery when a FIFO fills up. I also injected a parity error while a FIFO was full and tested whether an unread FIFO triggered a soft reset after 30 clock cycles.

The design used **307 logic elements and 384 memory bits** on an Intel MAX 10 FPGA, according to the Quartus Prime fitter report.

## SystemVerilog class-based verification

I built self-checking testbenches for an 8-bit ripple-carry adder and two 4-bit up/down counters. A generator creates randomized inputs, a driver applies them, and a monitor sends the observed signals to a scoreboard through a mailbox.

| Project | What I verified |
| --- | --- |
| [8-bit ripple-carry adder](https://github.com/saimadhava9/SV_ClassBasedVerification/tree/master/SV_Adder) | Compared the sum and carry-out with a 9-bit arithmetic reference. A separate exhaustive RTL simulation checked all 131,072 input combinations. |
| [Asynchronous-reset counter](https://github.com/saimadhava9/SV_ClassBasedVerification/tree/master/SV_Async_Counter) | Checked parallel loads, wraparound between 2 and 14, and reset to 2 between rising clock edges. |
| [Synchronous-reset counter](https://github.com/saimadhava9/SV_ClassBasedVerification/tree/master/SV_Syn_Counter) | Checked the updated 1–10 RTL for both wrap directions and verified that reset takes priority over load at the rising clock edge. |

One timing bug made the counter look a cycle behind. I moved the driver to the falling clock edge and sampled the output 1 ns after each rising edge or reset assertion. That let me check whether the asynchronous reset took effect before the next rising edge.

## More hardware projects

| Project | What I built or tested |
| --- | --- |
| **8-bit pipelined ALU** | Designed and simulated the ALU in Cadence, then inspected waveforms to check timing across pipeline stages. |
| **Low-voltage SRAM** | Varied supply voltage and transistor sizing to study read and write stability, static noise margin, and power consumption. |
| **FPGA validation** | Checked ALU outputs and state transitions for a six-state traffic-light controller on a DE10-Lite board with an Intel MAX 10 FPGA. |
| **8×8 LED matrix** | Built a Verilog controller that scans rows and cycles through seven animation frames stored in ROM. |
| **CMOS arithmetic circuits** | Designed transistor-level adder and subtractor circuits in Cadence and measured their area and response time. |

## Tools and skills

- **RTL design** · Verilog, SystemVerilog, finite state machines, FIFOs, packet routing, counters, pipelined datapaths
- **Design verification** · Class-based testbenches, constrained-random stimulus, directed tests, scoreboards, mailboxes, virtual interfaces, clocking blocks, modports
- **Debugging and validation** · Waveform analysis, parity error injection, reset timing, boundary testing, FPGA validation
- **EDA tools** · Synopsys VCS, QuestaSim, Intel Quartus Prime, Cadence, Icarus Verilog
- **Hardware** · DE10-Lite, Intel MAX 10 FPGA, Raspberry Pi, Arduino
- **Programming** · Python, C, C++, MATLAB
