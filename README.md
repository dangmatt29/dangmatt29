# Hi, I'm Mattia 👋

Electronic engineer moving into software. I design analog and power-management
ICs at **Analog Devices**, and I work on Linux every day: I write Python, C and
HDL to automate, test and verify engineering work. I'm based in **Wrocław,
Poland**.

What I care about: understanding code I didn't write, finding the bug before it
ships, and proving a fix with a test.

## Projects

| Repository | Language | What it shows |
|---|---|---|
| [vending-machine-msp430](https://github.com/dangmatt29/vending-machine-msp430) | C | Review of my own firmware (missing `volatile`, off-by-one, blocking ISRs, timer drift), a rewrite with a testable state machine and a lock-free queue, sanitizer-checked unit tests in CI |
| [vending-machine-fpga](https://github.com/dangmatt29/vending-machine-fpga) | VHDL | Latch, derived clock and sim/synth mismatch fixed; synchronized, debounced inputs; self-checking GHDL testbench |
| [cinemood-webos](https://github.com/dangmatt29/cinemood-webos) | JavaScript | A TV app for LG webOS that I learned to build from scratch, tested on the real device |

## MSc thesis (code not public)

A battery-less implantable chip in 28-nm CMOS, powered and controlled only by
ultrasound, within a power budget of about 250 nW. Besides the analog power
path, I wrote the digital receiver in Verilog: a non-coherent BPSK demodulator
with reset and input synchronizers against metastability, plus a clock divider.
Both were synthesized from standard cells and verified across process corners
and after layout.

## Toolbox

C · Python · Verilog / VHDL / Verilog-A · Linux · gcc, Make, sanitizers · GHDL, Icarus · Cadence Virtuoso · AI-assisted development, always verified with tests

📫 [LinkedIn](https://www.linkedin.com/in/mattia-consoli-5a25781bb/)
