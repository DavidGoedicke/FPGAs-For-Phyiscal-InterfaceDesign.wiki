## Project goals
This repository is to document my personal progress from learning Verilog and FPGAs.

### Motivation
This project explores FPGA accaleration capabilities from the perspective of an interaction designer; specifically:

1. What are affordances of FPGAs that are relevant for building interactive devices?
   1. What are specific interactions these affordances enable?
      1. Physical-Interaction (Buttons, encoders, etc.) ?
      2. CNN/DNN processing?
2. Conceptualizing Hardware and Software?
   1. What is available hardware? (price/performance/integration)
      1. What basic tooling exists?
   2. What are differences between between MicroControllers/SBCs vs. FPGA?
   3. How to spec hardware, predict requirements etc.
3. How to think about implementation?
   1. How does "programing" work for FPGAs:
      1. Verilog/VHDL - yea its not a programing language.
      2. Unit testing? RTL simulation?
   2. Tools and Environments? (open-source?)
      1. Programing Tools
         1. [Icestorm (FPGA-Wars)](http://fpgawars.github.io/)
         2. F4PGA
         3. ...
      2. Code Generation tools
         1. [nngen (CNN/DNN inference)](https://github.com/NNgen/nngen)
         2. ...
         3. ...
4. Example implementations
   1.  With IceStudio and designing physical interaction
   2.  With F4PGA and NNGen example model.
   
