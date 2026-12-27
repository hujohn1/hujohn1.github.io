+++
date = "2026-09-24"
weight = 1
title = "Bluetooth Macropad"
image = "macropad-keyboard-test.jpg"
cad = "pcb-render.png"
summary = "Custom nRF52840 keyboard PCB running ZMK firmware."
aliases = ["/posts/building-a-bt-macropad-with-the-nrf52840plus/"]
description = "Bluetooth macropad with a custom PCB, designed in KiCad around the Seeed XIAO nRF52840 Plus and running ZMK firmware."
period = "September 2026"
role = "Solo project"
status = "Working; rotary encoder still unstable"
tools = ["KiCad", "ZMK firmware", "nRF52840 Plus"]
links = [{ name = "Video", url = "https://youtu.be/qJX9LS07LZ4" }, { name = "ZMK config", url = "https://github.com/hujohn1/zmk-config" }]
+++
{{< video id="qJX9LS07LZ4" title="Bluetooth macropad demo" poster="macropad-keyboard-test.jpg" >}}

I was interested in working with BT and NFC, so what better way to experiment than to make a small keyboard? 
In the last iteration of my adventure with keyboards, I routed an ATmega328P by myself with no status LEDs and no way to debug anything besides tracing with a multimeter, so I resolved to create a working circuit board this time with some more proper documentation. 

Originally, I had started routing the RF chip antenna myself, but I found myself referring to the Seeed XIAO schematic, so I decided screw it, might as well use what they already had. 

## Hardware

I decided on the Seeed XIAO nRF52840 Plus for its adequate pins for my purpose, low quiescent current draw, and Bluetooth capability. The regular nRF52840 has too few pins for the key matrix rows and columns AND the SCL/SDA AND two extra EC11 pins. I did some quick Google searches for the average current draw of a keyboard in both on and off states and found a suitable LiPo and its JST 2.0 connector. 

## Schematic  

Peep the test points.

{{< fig src="schematic.png" alt="KiCad schematic of the macropad: XIAO module, key matrix, encoders, OLED and test points" width="700" >}}Schematic in KiCad{{< /fig >}}


## PCB Layout
{{< fig src="pcb-render.png" alt="KiCad 3D render of the macropad PCB with switches and rotary encoder" width="700" >}}PCB render in KiCad{{< /fig >}}

Routing was generally straightforward and I knew the layout I wanted already. 

## Assembly 
I ended up soldering the castellated holes with solder paste and a hot plate sourced from the school. Thanks Chris!

## Firmware

I decided on using the ZMK firmware, which is well supported for the Nordic line of semiconductors, Pro Micros, and most other keyboard enthusiast microcontroller boards. 

It was relatively straightforward to get working. 
I flashed the UF2 built through GitHub Actions by copying it to the bootloader over the USB port on my computer. 
It took some time to figure out how to edit the syntactical sugar like the keymap, definitions, etc.

## Problems

I could not get the rotary EC11 knob to work for some reason. \
The quadrature pins were taken from an obscure forum but it showed significant instability in scrolling. \
[WIP] I will need to use a logic analyzer and pinpoint this. 

## Takeaways and what I learned

* Sometimes paying a few more dollars for the non-cheap clone can be worth it. 
* Always think about the physical orientation of parts. In retrospect, I would have used pin headers for the nRF52840 instead of soldering it directly. 

That's all from me! See you next time.
