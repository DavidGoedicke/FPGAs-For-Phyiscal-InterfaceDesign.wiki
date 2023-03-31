## Whats is Ixe?

Writing Verilog `code` and configuring (programming) and FPGA is fundamentally different from programing an MCU. In this exsersize we replicate the behavior from the Arduino code from the [Nikolas Martelaro's Interaction Engine (IxE)](https://nikmart.github.io/papers/interactionEngine.pdf) with the [TinyFPGABx](https://tinyfpga.com/bx/guide.html)

From the paper's abstract:
```markdown
The Interaction Engine is a framework for prototyping interactive, connected devices based on widely available single-board Linux computers. With microcontrollers, networking, and modular open-source software, these modules enable interaction modalities such as audio, video, tangible, and digital interfaces to be embedded into forms that go beyond traditional computing.
```

The bases of the project is the combination of an Arduino with a RaspberyPi over USB as shown below.
![Arduino based Setup](images/ixe_arduino.png)
to this:
![FPGA based setup](images/ixe_FPGA.png)

## What is the Ardunios task?

In the starting example the arduino fullfills two functions.

First, it listens to the serial port that is connected to the RaspberryPi and turns its LED `on` when it recieves an `H` character. (And `off` if anythingelse is recieved.)
```c
// read the character we recieve on the serial port from the RPi
  if(Serial.available()) {
    inChar = (char)Serial.read();
  }
  // if we get a 'H', turn the LED on, else turn it off
  if(inChar == 'H'){
    digitalWrite(led, HIGH);
  }
  else{
    digitalWrite(led, LOW);
  }
```

The second behavior is sending the state of a push button over the serial port as shown here:
```c
// Button event checker - if pressed, send message to RPi
  int newState = digitalRead(button);
  if (buttonState != newState) {
    buttonState = newState;
    if(buttonState == HIGH){
      Serial.println("light");
    }
    else{
      Serial.println("dark");
    }
  }
```

[These code segments](https://github.com/nikmart/interaction-engine/blob/master/helloYouSketch.ino) are executed sequentially. In this small example this will not cause problems as the ardunio opperates fast enough to handle all incoming requests. However if more complex opperations are required the Ardunio can quickly become overwhelemd which will leed to delays and missed messages. 
## Hardware PreRequisist:
In this project we work with the [TinyFPGABx](https://tinyfpga.com/bx/guide.html).  and we program the FPGA using the [IceStudio software](https://icestudio.io) released by [FPGAwars](http://fpgawars.github.io). To make interfacing with other devices easer we also use the (Collection-stdio)[https://github.com/FPGAwars/Collection-stdio].

## Replicating the behavior in Verilog and IceStudio?
This functionality can be replicated sapratly just as the behavior in the Arduino code is separated above. 
First we handle the incoming serial-data.  

In IceStudio it looks like this:
![Final Incoming Data Handler](images/ixe_fpga_Incoming.jpg)
On the left side we select the pin through which the recieviong serial port connects to the RaspberryPi. The pin is connected to a serial interface that converts the serial data into one byte of data. This data byte then is compared against a value that represents the chacter `H`, which is `0x48` in the heaxadecimal system. If that is the case we turn on the light py turning the output `exec` to `1`.  In any other case we turn it to `0`. 

```verilog
always @(posedge clk) begin
    if (data == 8'h48) begin
        // trigger output if values match
        exec = 1;  
    end else begin
        // reset output if values don't match
        exec = 0;  
    end
end
```

The second part of the code below handles the button input. It can be seen in the picture below:
![Final Outgoing Data Handler](images/ixe_fpga_Outgoing.jpg)
From left to right the folloiwing things happen. 
1. The input PIN is selected. In our case it is `PIN_15`.
2. The selected pin is is pulled HIGH ([Similar to how that works in an Arduino](https://docs.arduino.cc/built-in-examples/digital/InputPullupSerial))
3. The signal gets cleaned up by [debouncing](https://www.microcontrollertips.com/debouncing-switches-in-hardware-and-software-faq/). 
4. The verilog code(also shown below) then detects if there was a state change in the button and sets a register with outgoing data to a specific data, while also pulling `txmit` high for one clock cycle. 
5. This causes the attached serial driver to send data out over the selected sends port on `PIN_24`. 


```verilog
reg [7:0] output_value;
reg last_button_state;


always @(posedge clk) begin
    if (button==1'b1 && last_button_state==1'b0) begin
        last_button_state<=1;
        output_value <= 8'h44;// ASCII 'D'
        txmit=1;
    end else if (button==1'b0 && last_button_state==1'b1) begin
        last_button_state<=0;
        output_value <=8'h4C;// ASCII 'L'
        txmit=1;
    end else begin
        txmit=0;
    end
end

assign data = output_value;
```

## Summary and next steps.
