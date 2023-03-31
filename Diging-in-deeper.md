### How to approach FPGA programming?

It is important to remember that this technology was not orginially design to be a flexible piece of hardware where many small adjustments are possible. Hence, the tools and farmworks for working with these chips designed from a perspective of an electrical or hardware engineer, enabeling them to implement a certain behavior given a predefind requirment. The tool that we are using in this exsersice IceStudio is already much more tailourd towards experimentation, espeically when some standard components are included.  



Conceptualizing Hardware and Software?
   1. What is available hardware? (price/performance/integration)
      1. What basic tooling exists?
   2. What are differences between between MicroControllers/SBCs vs. FPGA?
   3. How to spec hardware, predict requirements etc.
      1. Key performance Factors?? 
            1. MHZ
            2. Pin count
            3. Voltage Range
            4. Hard IP(?)
            5. Tooling?
   4. Verilog/VHDL - yea its not a programing language.
      1. How does a simple dfinition look like?
         1. Here is anopther way how to show this flow?
      2. Using IceStudio for our exsersize
         1. Graphical representation?
      3. other Sythesize tools (open source)
         1. Open source vs. closed sources
   5. Whats does IP stand for?
      1. Hard IP vs Soft IP
      2. Where to find it?
   6. Test driven development?
      1. How does this not fit to interactive device design?



## How do we know it works?
Testing procederer for Arduino vs. FPGAs:

### Simulation
Arduino early examples
FPGAs RTL simulation.
    Writing example data. 