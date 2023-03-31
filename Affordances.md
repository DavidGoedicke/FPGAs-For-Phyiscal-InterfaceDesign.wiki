## How to think about FPGAs?
Field Programmable Gate Arrays (FPGAs) are fundamentally different the microcontrollers(MCU). While they look somewhat similar, the way they operate is fundamentally different. An MCU executes instructions for each core on the controller. We used Adafruit's `Metro Mini 328 V2` in this comparison. We will contrast the provided examples and their implementations more in the [IxE-Hello World](IxE-HelloWorld).  
<img src="https://github.com/DavidGoedicke/FPGAs-For-Phyiscal-InterfaceDesign/wiki/images/MetroMini.jpeg" alt="MetroMini" width="300" ><img src="https://github.com/DavidGoedicke/FPGAs-For-Phyiscal-InterfaceDesign/wiki/images/tinyfpgabx.jpg" alt="TinyFPGA BX" width= "300" >



### Super Short technical History:
 Altera released the first chips that carried the name Field Programmable Gate Array in the early 1980s (now owned by Intel). It was a critical technology for military and network communication through reconfigurable and highly parallel nature. 

 ### How to think about an FPGA?

The core element of an FPGA is not a [processor](https://en.wikipedia.org/wiki/Microcontroller) but many lookup tables (LUT), which can be programmed to change how multiple inputs of binary state `wires` relay to one output. These are often represented as [truth tables](https://en.wikipedia.org/wiki/Truth_table) and act as various combinations of [logical gates](https://en.wikipedia.org/wiki/Logic_gate). 

Modern implementations of LUTs are combined into logic cells with additional features like carry-over wires that make interconnection for special applications easier. 
Modern FPGAs also contain additional components, like memory cells that can store data, co-processors (particularly useful to compute floating-point math), and many more.  

One last important feature of FPGAs is the use of a clock and the difference between sequential and combinatorial logic. 

LUTs by themself could only implement combinatorial logic. Given an input, the FPGA would produce an output. However, when dealing with streams of data is helpful to move data through the FPGA with the help of a clock. D-FlipFlops and registers are often terms used in the context. These are ways of storing and forwarding data through the FPGA. Their contents can be reset, changed, and passed to other logic cells or registers. 
These elements act like waypoints for the data as it moves through the FPGA. In our example later, several defined registers. Look for `variables` are a `reg` like, e.g., 
```verilog 
reg [7:0] output_value;
```

The different components of an FPGA are then connected using a lattice that allows the different LUTs and registers to pass data between each other and to the input and output pins. 

The truth table of the LUTs,  how the lattice interconnects, and initial values for the registers are the core part of what gets programmed onto an FPGA. These defined the behavior of the logic circuit.

The final feature that we want to discuss here is the clock. The clock is a unique interconnected element of the FPGA that can connect easily to almost every element on the chip. For each `tick` (the clock signal going from LOW to HIGH), the output of LUTs is forwarded, and registers acquire new data.   
This will become important later as most data is only evaluated when it is valid. Remember this when seeing code like 
```verilog
always (posedge clk) begin
```


It is optional to understand these features for our purposes and experimentation, but it is essential to remember them as you work towards more complex implementations.



## What advantages does an FPGA hold for building interactive devices?

Several advantages make the use of an FPGA for interactive devices particularly useful.

1. **Low Power Consumption** Commonly, parts of chips can be set to sleep and provide ultra-low power performance. Many chips already support the [low power logical level](https://en.wikipedia.org/wiki/Logic_level#Logic_voltage_levels) of just `1.8V - 1.2V`. Devices operating primarily in the background and having only a few daily interactions could use such a chip to provide long battery life.
2. **Advanced Processing** While floating-point computation usually is not supported on FPGAs, integer implementations of complex mathematical models can provide complex processing in a minimal form factor. This could be computing a spectrogram on audio data or running Machine Learning algorithms. A consumer example device for this would be [HTC's VR controller](https://www.ifixit.com/Teardown/HTC+Vive+Teardown/62213), in which sensors need to be polled at specifics times and a high frequency. 
3. **Guaranteed behavior** One features that's particularly important for critical application is the guaranteed state characteristic of an FPGA. During the development process, unknown states can become quickly apparent. Alternatives like MCUs or ARM processors are always at risk of getting stuck on a task that takes longer than expected. While Real-Time operating systems address this concern, guaranteed timing, and processing still become tricky. On the contrary, an FPGA can run several types of operations in parallel and easily handle processing and data delays. 
   
Be it low-latency applications, high and parallel in- and output, or low-power devices. These application areas can create problems for microcontrollers as they only perform one task at a time. An FPGA, on the other hand, is designed to handle things in parallel with high throughput.  
