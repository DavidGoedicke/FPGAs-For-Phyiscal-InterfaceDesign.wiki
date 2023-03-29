## How to think about FPGAs?
Fiel Programable Gate Arrays (FPGAs) are fundamentally different the microcontrollers(MCU). While they look rather similar, the way they opperate is fundamentally different. An MCU exectues instruction for each core on the controller. In this compariosn we used Adafruit's `Metro Mini 328 V2`. We will contrast the provided examples and their implementations more in the [IxE-Hello World](./IxE-HelloWorld.md).  
![MetroMini](images/MetroMini.jpeg) vs. ![TinyFPGABX](images/tinyfpgabx.jpg)


### Simple technical background :
 * To understand better where this technology comes from its worth looking into its history for a moment. 
 * The first chips that carried the name of Fieldrpgrammable gate array where released in the early 1980s by Altera (now owned by Intel). In general these chips consist of 2 parts. 
   
### How to think about an FPGA?

The core element of an FPGA is a LookUpTable(LUT), that can be programmed to change how multiple inputs relay to one output.  Modern versions of FPGAs also contain additional components, like memory cells that can store data, co-processors (particularly useful to compute floating-point math) and many more.  

Modern implementations of LUTs are combined into logic cells that have additional features like carry over wires that make interconnection easier. For our purposes and exprimentation it is not important to understand what these features are but important to remember as you work towards more complex implementations.

One last important feature of FPGAs is the use of a clock and the difference between sequential and combinatorial logic. 

LUTs by themself could only implement combinatorial logic. Given an input the FPGA would produce an output. However when dealing with streams of daat it is really usefull to move data through the FPGA with the help of a clock. D-FlipFlops  and registers are often tearms used in the context. These are essentially ways of stooring and fowarding data through the FPGA, their contects can be reset , updated and forward to other logic or other registers. 
These elemts act like waypoints of data as it moves its waty through the FPGA. 

* First: LookUpTables (LUTs), these are essentially memory cells that controll how inputs, relate to an ouput. These tables work essentially as logical cells. Different FPGAs have different types of LUTs. They differ in how many inputs and outputs they have, and if there are additional features like ["carrybit" outputs](https://www.fpga4fun.com/Counters4.html).
   * Second: Connecting lattice, This is basically like a switch board where the different LUTs are connected to inoputs, outputs and each other.


* Similar to a micriocontroller everything is sycrnoized by a clock. Using the clock and sycnrozign and chaning actions using the clock is an essential stpe in high end FPGA development. 


## What advantages does an FPGA hold for building interactive devices?

There are several advantages that make the use of an FPGA for interactive devices particularly useful.

1. **Low Power concumption** Commonly parts of chips can be set to sleep and provide ulta low power performance. Many chips already support the [low power logicel level](https://en.wikipedia.org/wiki/Logic_level#Logic_voltage_levels) of just `1.8V - 1.2V`. Devices that opperate mostly exissit in the background and have only few interactions through out the day could use such a chip to provide long battery life.
2. **Advanced Processing** While floating point computation is not normally support on FPGAs integer implementartions of complex mathmatical models can provide complex processing in a particularly small form factor. This could be computing a spectrogram on audio data or running Mashine Learning algorythms. A consumer example device for this would be [HTC's VR controller](https://www.ifixit.com/Teardown/HTC+Vive+Teardown/62213) in which sensors need to be polled at specifics times and at a high frequency. 
3. **Guaranteed behavior** One features thats particularly important for critical application is the guaranteed state characteristic of an FPGA. During the development process unknown states can be come easily apparent and clearly apparent. Alternative technologies like, MCU or processors always run the risk of getting stuck on a task that takes more time then expected; and while Real-Time opperating systesm address this concern guaranteed timing and processing still becomes tricky. On the contrary and FPGA can run several types of opperations in parallel and easly handle processing and data delays. 
   
Be it low-latency applications, high and parrallel in- and out-put,or low-power devices. All of these applications areas can created problems for microcontrollers as they only perform one task at a time. An FPGA on the other hand is design to handle things in parallal with high through put.  
