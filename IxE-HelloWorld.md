## Whats is Ixe?

What are the components?
What do they do?
What would we want to replace?
Is this replacment all that meaningfull? vs. what would make it meanguifull

## Replicated setup?
Functional description of the MC code.

Replication of the functionality in psuedo code Verilog.
Detecting and executing actions on incoming serial data:

```verilog
always @(posedge clk) begin
    if (data == 8'h4C) begin
        // trigger output if values match
        exec = 1;  
    end else begin
        // reset output if values don't match
        exec = 0;  
    end
end
```


Sending data based on an a sensor:
```verilog
reg [7:0] register_value;

always @(posedge clk) begin
    if (button) begin
        register_value <= 8'h62;// ASCII 'b'
        txmit=1;
    end else begin
        txmit=0;
    end
end
  
assign data = register_value;
```



## How do we know it works?
Testing procederer for Arduino vs. FPGAs:

### Simulation
Arduino early examples
FPGAs RTL simulation.
    Writing example data. 

## Summary and next steps.
Working comparison