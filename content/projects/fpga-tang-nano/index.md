+++
title = "FPGA Experiments"
image = "tang-nano-20k-pinout.png"
summary = "Verilog on the Tang Nano 20K (Gowin GW2AR-18)."
date = "2026-03-03"
weight = 7
hideFromHome = true
description = "First steps in Verilog on a Sipeed Tang Nano 20K: LUTs, clocked logic, pin constraints and a one-second LED blink."
period = "March 2026"
role = "Solo project"
status = "Learning project"
tools = ["Verilog", "Gowin IDE", "Tang Nano 20K"]
+++

Most of my digital work up to this point had been on microcontrollers, so I wanted to get some exposure to the other half of digital design: describing hardware instead of writing firmware for it. I picked up a Sipeed Tang Nano 20K, which is built around a Gowin GW2AR-18 with a 27 MHz onboard crystal, mostly because it was cheap and well documented.

{{< fig src="tang-nano-20k-pinout.png" alt="Tang Nano 20K pinout diagram" width="700" >}}Tang Nano 20K pinout. Diagram by [Sipeed](https://wiki.sipeed.com/hardware/en/tang/tang-nano-20k/nano-20k.html).{{< /fig >}}

## LUTs and logic fabric

An FPGA implements logic with lookup tables rather than fixed gates. A k-input LUT is a 2^k-bit SRAM addressed by its inputs, so a 4-input LUT can realize any Boolean function of four variables by loading the corresponding truth table. Synthesis decomposes your design into these functions, and the bitstream is essentially the contents of every LUT plus the configuration of the routing.

Each LUT is paired with a flip-flop in a logic cell, which gives you either combinational output or a registered output on the clock edge. Larger functions get split across multiple LUTs and stitched together through the programmable interconnect, which is also where most of the delay ends up. The GW2AR-18 has 20,736 LUTs, which sounds like a lot until you start counting.

## Verilog

The main adjustment was that Verilog describes hardware that all exists concurrently, so reading it top to bottom like C gets you the wrong mental model.

* `assign` statements are continuous: combinational logic and wires.
* `always @(posedge clk)` blocks infer flip-flops.
* Non-blocking assignments (`<=`) in clocked blocks so every register samples on the same edge; blocking assignments (`=`) in sequential logic are how you accidentally build something other than what you meant.
* Modules are instantiated and wired by port, the same way you'd place parts in a schematic.

## Hello world: blinking an LED

{{< fig src="gowin-editor.png" alt="Gowin IDE with a new Verilog file open" width="700" >}}Gowin IDE with the Verilog source open. Screenshot by [Sipeed](https://wiki.sipeed.com/hardware/en/tang/tang-nano-20k/example/led.html).{{< /fig >}}

My first project in the Gowin IDE was the classic LED blink. A counter runs off the 27 MHz clock, so counting to 26,999,999 takes one second. When it rolls over it raises a flag for one cycle, and a second block flips a register on that flag. That register drives the LED pin.

Two details are easy to miss here. The counter has to be 25 bits wide, because 24 bits only reach 16,777,215 and the comparison would never be met. The output port also needs its own `assign`, or the logic runs without ever reaching the pin.

```verilog
module led_blink(
    input i_clock,
    output o_led
);
//count 1 second
parameter count_value = 26_999_999;

reg[24:0] cnt = 0;
reg cnt_flag;

always @(posedge i_clock) begin
    if(cnt < count_value) begin
        cnt <= cnt + 1'b1;
        cnt_flag <= 1'b0;
    end
    else begin
        cnt <= 25'd0;
        cnt_flag <= 1'b1;
    end
end

reg IO_voltage_reg = 1'b0;

always @(posedge i_clock) begin
    if(cnt_flag)
        IO_voltage_reg <= ~ IO_voltage_reg;
    else
        IO_voltage_reg <= IO_voltage_reg;
end

assign o_led = IO_voltage_reg;

endmodule
```

{{< fig src="gowin-floorplanner.png" alt="Gowin FloorPlanner I/O constraints" width="700" >}}FloorPlanner, where the ports are assigned to physical pins. Screenshot by [Sipeed](https://wiki.sipeed.com/hardware/en/tang/tang-nano-20k/example/led.html).{{< /fig >}}

The Verilog only describes logic. A separate constraints file tells the tools which physical pins the ports land on: the 27 MHz crystal comes in on pin 4, and LED0 is on pin 15.

```
IO_LOC "o_led" 15;
IO_PORT "o_led" IO_TYPE=LVCMOS18 PULL_MODE=UP DRIVE=8 BANK_VCCIO=1.8;
IO_LOC "i_clock" 4;
IO_PORT "i_clock" IO_TYPE=LVCMOS18 PULL_MODE=UP BANK_VCCIO=1.8;
```

From there it's synthesize, place and route, and flash the bitstream over USB. Reading the synthesis report is where the theory tied together: it tells you exactly how many LUTs and registers your few lines of Verilog turned into.

{{< fig src="gowin-place-route.png" alt="Gowin place and route output" width="700" >}}Running place and route. Screenshot by [Sipeed](https://wiki.sipeed.com/hardware/en/tang/tang-nano-20k/example/led.html).{{< /fig >}}

## Next

Simulation with testbenches before touching hardware, then real projects like PWM, a UART and timing constraints.

That's all from me! See you next time
