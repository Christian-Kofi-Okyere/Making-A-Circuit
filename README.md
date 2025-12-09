## Project1_cokyer26

This repository contains a small collection of Quartus/Altera projects for a CS232 assignment. It includes three block-diagram (BDF) designs and associated testbench and support files.

Structure
- `prime/` - Quartus block-diagram for a 4-input combinational design (file: `prime.bdf`) and related testbench outputs (`testbench.vcd`, `.vhd.bak`).
- `primeExtension/` - Extended prime logic implemented as a BDF (`primeExtension.bdf`) and a VHDL testbench (`testbenchExtension.vhd`).
- `traffic/` - Traffic-light controller implemented in BDF (`traffic.bdf`) with an `lpm_counter` component and other supporting files (`lpm_counter0.*`).
- `CS232 - Project1 Report_cokyer26.pdf` - project report.

Notes
- These files are Quartus-generated block-diagram format files. Do not edit `.bdf` files in a plain text editor if you plan to continue editing them in the Quartus Block Editor — doing so may corrupt the files.
- VHDL testbenches and `.vcd` waveform dumps are present for simulation/inspection.

How to open and run
1. Open Intel Quartus (or Quartus II) and open the corresponding project or create a new project and add the `.bdf` file.
2. Use the Block Editor to view or modify the design graphically.
3. To simulate, either use Quartus integrated simulation flow (if configured) or export/compile and simulate with ModelSim / QuestaSim using the provided VHDL testbench files.

Quick tips
- Back up `.bdf` files before editing with a text editor.
- The BDF files include Altera copyright headers — respect licensing when using Altera/Intel tools.

If you want, I can:
- Add more detailed build/simulation steps for your OS and tool versions (e.g., ModelSim commands on macOS).
- Generate a minimal Quartus project file skeleton to make opening the designs faster.

Files added:
- `README.md` — this file.

Contact
If you'd like changes or extra details (simulation commands, screenshots, or a short how-to), tell me which project to document first.
