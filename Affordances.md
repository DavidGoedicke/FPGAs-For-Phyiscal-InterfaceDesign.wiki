## What are affordances of FPGAs?
* FPGAs are fundamentally different the microcontrollers. 
  * They do not execute code but instantiate piure logic into the chip. 
  * Its imilar to programming as in Microcontrollers like an arduino also "just" follows logical instructions.
  * The fundamental difference is that all exsisting logic is evaluated simulatanisouly(kind of). 
  * In many ways it helps to think of an FPGA as a processing pipelines where data comes and and goes out at the same time, all the time. 
  * Different pipelines can be turned on and off by means of states that can controll parts or the entire FPGA. 

### Simple technical background :
 * To understand better where this technology comes from its worth looking into its history for a moment. 
 * The first chips that carried the name of Fieldrpgrammable gate array where released in the early 1980s by Altera (now owned by Intel). In general these chips consist of 2 parts. 
   * First: LookUpTables (LUTs), these are essentially memory cells that controll how inputs, relate to an ouput. These tables work essentially as logical cells. Different FPGAs have different types of LUTs. They differ in how many inputs and outputs they have, and if there are additional features like ["carrybit" outputs](https://www.fpga4fun.com/Counters4.html).
   * Second: Connecting lattice, This is basically like a switch board where the different LUTs are connected to inoputs, outputs and each other.
* Modern FPGAs cetainly have more commponents like included microcontrollers, DigitalSignalProcessing(DSP) units etc. Memory cells etc. 
* Similar to a micriocontroller everything is sycrnoized by a clock. Using the clock and sycnrozign and chaning actions using the clock is an essential stpe in high end FPGA development. 

Historically FPGAs are often use in high speed data rate applications like networking and military applications. Any environment where some flexilbity is require and developing an entire ApplicationSpecificCircuit (ASIC) would not be too expensive.


## How and what is relevant for building interaction?

* Now that we understand how an FPGAs works internally What does this mean for building phyiscal devices.
* What does fast data processing mean?
*  Quick response
*  Continues
* How about small devices power concuption?

Ultimatly FPGAs for interactive devices always become relevant and important in extreme applications. Be it low-latency applications, high and parrallel in- and out-put,or low-power devices. All of these applications areas can created problems for microcontrollers as they only perform one task at a time. 

### Example:
https://www.ifixit.com/Teardown/HTC+Vive+Teardown/62213 HTC vive

### What are specific interactions that these  affordances enable?
#### Physical-Interaction (Buttons, encoders, etc.) ?
#### Advanced data processing (CNN/DNN)?