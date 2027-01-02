+++
title = "ICARUS: 36V Motor Controller"
image = "board-front.png"
cover = "board-back.png"
cad = "board-front.png"
summary = "Three-phase inverter for brushless motors, built around an STM32F767. WIP."
date = "2027-01-01"
weight = 1
draft = false
description = "ICARUS, a compact 36V three-phase inverter for BLDC and PMSM motors: STM32F767, 60V MOSFETs, per-phase current sensing and CAN, designed in KiCad."
period = "December 2026 – present"
status = "Rev A layout finished; testing and firmware next"
tools = ["KiCad", "STM32F767", "Fusion 360"]
links = [{ name = "GitHub", url = "https://github.com/hujohn1/stm32-bldc-motor-controller" }]
+++

{{< fig src="board-front.png" alt="KiCad render of the front of the ICARUS motor controller" width="700" >}}Render of the front{{< /fig >}}

ICARUS is a 36V motor controller for BLDC and PMSM motors. It inverts a DC battery input into three-phase PWM. I made it to learn how ESCs work.

It's based on PoleZero's EasyEDA design, which I redrew in KiCad and made smaller. Rev A is in the testing phase.

## What I changed

* About 50% less board area
* About 47% shorter switching loop
* CAN
* Reverse polarity protection, fuse and TVS diode on the battery input
* XT30 battery connector
* OLED

## Power
### Battery input

{{< fig src="battery-input-schematic.png" alt="Schematic of the battery input: XT30, 15A fuse, P-channel MOSFET, Zener diode and bulk capacitors" width="700" >}}Battery input. VM is the protected battery voltage. The TVS diode (D7) is also on VM, next to the buck.{{< /fig >}}

Icarus starts with a 24-42V input which is sourced through an XT30-M plug, to prevent plugging in leads backwards. Next is a 15A fuse.

If the plug fails, there is a PMOS rated for 60V and 80A in series with the input. With correct polarity the body diode conducts first, then the 100k gate pulldown drives Vgs negative and enhances the channel. With reversed polarity Vgs never goes negative and the body diode blocks. A 12V Zener clamps Vgs. I am aware that there are other methods of RPP, like a series diode, however this is good because the conduction loss is much lower. Shoutout Haase Industries.

The bulk capacitance is a 1200uF electrolytic for the ripple current, with three 1uF ceramics in parallel for the high frequency content.

The TVS diode used is the SMDJ43A, which clamps input transients. Its 43V standoff sits just above a fully charged 10S pack (42V). Breakdown is 47.8V to 52.8V, and peak pulse power is 3000W (10/1000us). At the rated 43.2A it clamps at 69.4V, which exceeds the 60V Vds rating of the MOSFETs, so they're only protected at lower surge currents.

Conduction loss at 15A, series diode vs PMOS:

{{< fig src="eq-rpp-heat.png" alt="Diode: 15 A x 0.5 V = 7.5 W. MOSFET: (15 A)^2 x 8.4 mΩ = 1.9 W" width="320" >}}{{< /fig >}}

### 36V to 12V to 5V to 3.3V

| Stage | Part | What it feeds |
|---|---|---|
| Battery to 12V | TPS54360B buck converter | Gate drivers, 5V regulator |
| 12V to 5V | UA78M05 linear regulator | Hall sensors, 3.3V regulator |
| 5V to 3.3V | LM1117 linear regulator | STM32 and the rest of the logic |

A linear regulator from 36V to 12V would dissipate two thirds of its input power, so that stage is a buck. The 5V and 3.3V rails are low current, so they're linear.

The 12V buck regulator uses the TPS54360B, which already includes the high side MOSFET but is non-synchronous, so it needs an external catch diode and inductor. For 30% ripple at its rated 3.5A, the minimum inductance is about 15uH. I used the SXN SMDRI127-330MT, a shielded 33uH inductor rated for 3A.

The bootstrap capacitor is 100nF, which is what the datasheet recommends. The feedback divider scales the output down to the 0.8V internal reference, which sets it to 12V. LED4 indicates the 12V rail being powered.

From 12V to 5V, a UA78M05 linear regulator in a SOT-223 package is used along with input filter capacitors.

From 5V to 3.3V, a different regulator is used, the LM1117. There's only 1.7V of headroom from 5V to 3.3V, and the UA78M series has about 2V of dropout. The LM1117 has about 1.2V.

Fraction of input power dissipated in a linear regulator:

{{< fig src="eq-regulator-loss.png" alt="36V to 12V: 67% lost. 12V to 5V: 58% lost. 5V to 3.3V: 34% lost" width="462" >}}{{< /fig >}}

During the off time, the inductor current freewheels through the Schottky (D8). A Schottky is used for its low forward drop and negligible reverse recovery.

The standard buck equations give the output voltage, switching frequency, duty cycle and inductor ripple:

{{< fig src="eq-buck.png" alt="Vout = 11.97 V, switching frequency = 548 kHz, duty cycle = 33%, inductor ripple = 0.44 A" width="356" >}}{{< /fig >}}

## Half bridges

{{< fig src="phase-u-schematic.png" alt="Schematic of phase U: gate driver, two MOSFETs, gate resistors and current shunt" width="700" >}}Phase U{{< /fig >}}

Each phase is a half bridge with two 60V N-channel MOSFETs. The high side switches the phase to VM and the low side switches it to ground.

When the high side is on, its source sits at VM, so the gate has to be driven to about VM + 12V. The UCC27211 does this with a bootstrap capacitor, which recharges from 12V whenever the low side is on.

The main advantage of the half bridge is the low part count. I learned how they work from watching [MIT 6.622 Power Electronics](https://ocw.mit.edu/courses/6-622-power-electronics-spring-2023/): the two MOSFETs switch complementarily, and the average phase voltage is the duty cycle times VM. Dead time between transitions prevents shoot-through. I highly recommend watching the lectures for a good understanding.

The UCC27211 is rated for 120V on the boot pin, with 3.7A source and 4.5A sink.

Bootstrap droop per high side turn-on (135nC of gate charge, plus the 1nF Cgs capacitor):

{{< fig src="eq-bootstrap.png" alt="(135 nC + 11 nC) / 100 nF = 1.46 V" width="298" >}}{{< /fig >}}

Each gate has a 10Ω resistor for turn-on. Turn-off adds a second 10Ω in parallel through a Schottky, so it's about twice as fast. This gives more margin against shoot-through.
The gate resistors also damp ringing from the gate loop inductance.

Peak gate current and conduction loss at 15A:

{{< fig src="eq-gate.png" alt="Gate current: 12 V / 10 Ω = 1.2 A. MOSFET heat: (15 A)^2 x 1.9 mΩ = 0.43 W" width="279" >}}{{< /fig >}}

## Current sensing

Each phase has a 2mΩ low side shunt. A TLV2374 in a differential configuration amplifies it for the STM32's ADC. The output is biased to 1.65V, so the measurement is bidirectional.

{{< fig src="eq-current-sense.png" alt="Gain 22, sensitivity 44 mV/A, range ±37.5 A" width="311" >}}{{< /fig >}}

At 2mΩ, trace and solder resistance would add a significant error, so the sense traces are Kelvin connected at the shunt pads.

A net tie is used to help ensure a 4 wire Kelvin connection. It gives the ground side sense trace its own net, so KiCad doesn't merge it into the ground pour and it only connects at the shunt.

## Layout and routing

| Layer | What's on it |
|---|---|
| Front | Parts, phase copper, most of the signals |
| Inner 1 | Ground |
| Inner 2 | 36V, 12V, 5V and 3.3V |
| Back | Ground, more phase copper, the rest of the signals |

{{< fig src="stackup.png" alt="KiCad Physical Stackup page: 0.035mm outer copper, 0.2104mm prepreg, 0.0152mm inner copper, 1.065mm core" width="460" >}}The physical stackup in KiCad's Board Setup{{< /fig >}}

The stackup is a standard 1.6mm 4-layer board with 1oz outer copper and 0.5oz inner copper. The ground plane on inner 1 is only 0.21mm below the front layer, so return currents run directly under the traces and the loop inductance stays low.

I did the three phases first, then the gate and sense traces, the power rails, and the rest of the signals.

{{< fig src="power-stage-layout.png" alt="KiCad layout of the three half bridges and the motor terminal" width="450" >}}The three phases and the motor terminal{{< /fig >}}

### Phase pours

{{< fig src="phase-pours.png" alt="Phase U, V and W copper pours on the front and back of the board" width="700" >}}Front and back copper of the three phases in KiCad{{< /fig >}}

Each phase node is poured on both outer layers and stitched with about 20 vias. I kept the phase current off the inner layers, since they're thinner and can't dissipate heat as well.

More copper lowers the resistance but adds parasitic capacitance to a high dv/dt node, so I kept it close to the MOSFETs and the motor terminal.

On phase U, the Hall and PWM traces split the back copper into three pieces. I want to fix that in Rev B.

### Switching loop

{{< fig src="reference-layout.png" alt="Allegro's recommended half bridge layout with the MOSFETs facing opposite ways and the switching loop in red" width="560" >}}Recommended layout. Source: Allegro MicroSystems, [AN296215](https://www.allegromicro.com/-/media/files/application-notes/an296215-motor-drive-discrete-mosfet-bridge-design.pdf), Figure 3{{< /fig >}}

{{< fig src="phase-v-layout.png" alt="Phase V of the board in KiCad" width="560" >}}Phase V on my board{{< /fig >}}

The switching loop runs from the 2.2uF ceramic through both MOSFETs and back. Its parasitic inductance causes overshoot and ringing at every edge (V = L di/dt), so it should be as small as possible.

I referenced Allegro's layout, with the MOSFETs facing opposite ways. The capacitor connects straight to the bottom MOSFET's source, so the loop skips the shunt. It's about 30mm per phase. I don't have snubbers, which Allegro recommends.

### Gate and sense traces

Gate traces are 0.5mm and normal signals are 0.2mm. The wider trace lowers the gate loop inductance. The sense traces carry negligible current, so they stay at 0.2mm.

### Buck routing

{{< fig src="buck-layout.png" alt="Front copper of the buck converter with the chip, input capacitors, diode, inductor and feedback resistors labeled" width="600" >}}The buck converter in KiCad. U17 is the chip, D8 the diode and L1 the inductor.{{< /fig >}}

The input capacitors, chip and catch diode form the high di/dt loop, so they're placed tightly together. The switch node copper is kept small to limit EMI. The feedback divider sits at the FB pin, away from the inductor and switch node.

### Power layer

{{< fig src="power-layer.png" alt="Inner layer 2 split into 36V, 12V, 5V and 3.3V areas" width="560" >}}Inner layer 2 in KiCad{{< /fig >}}

Each rail is under the parts that use it. The 36V and phase zones have a custom 0.75mm clearance rule in KiCad. Ground has the lowest priority on the outer layers, so it fills in around everything else. There are 165 ground vias.

### STM32 pins

The microcontroller is the [STM32F767VIT6](https://www.digikey.com/en/products/detail/stmicroelectronics/STM32F767VIT6/6137854), a 216MHz Cortex-M7 with 100 pins.

{{< fig src="stm32-pins.png" alt="Schematic symbol of the STM32F767 with the signal connected to each pin" width="700" >}}STM32 pin connections from the schematic{{< /fig >}}

| Signal | Pins | Function |
|---|---|---|
| Phase PWM | PE8 to PE13 | TIM1 |
| Current sensing | PA0 to PA2 | ADC |
| I2C | PD12, PD13 | I2C4 |
| SWD | PA13, PA14, PB3 | Debug |
| Hall sensors | PE7, PB2, PB1 | Any pin with an interrupt |

The Hall sensors started on PD0 to PD2, on the left side of the chip. Their connector is on the right, so I moved them to free pins on that side to avoid crossing under the chip.

### Crystal

{{< fig src="crystal-schematic.png" alt="Schematic of the 16MHz crystal with two 10pF load capacitors" width="320" >}}The crystal and its load capacitors{{< /fig >}}

The HSE crystal is a 16MHz part specified for a 9pF load capacitance. The load it sees is the two capacitors in series, plus the stray capacitance of the traces and the STM32 pins. I estimated the stray at 3 to 5pF:

{{< fig src="eq-crystal.png" alt="CL = C4 x C5 / (C4 + C5) + Cstray = 5 pF + 3 to 5 pF = 8 to 10 pF" width="397" >}}{{< /fig >}}

With 10pF capacitors, that range is centered on the 9pF spec. Ignoring the stray would have given 18pF capacitors, which would load the crystal with 12 to 14pF and pull the frequency low. Longer traces add stray, so the crystal sits right next to the chip.

### Things I ended up redoing

* Turned the crystal 45° so both traces are short and about the same length
* Moved I2C away from the crystal

## Case

{{< fig src="case.png" alt="Fusion 360 case for the board, closed and with the lid off" width="700" >}}Snaps together or screws shut with four M3 screws{{< /fig >}}

The case is two parts, a base and a lid, and it's designed to be printed in PETG.

{{< fig src="board-back.png" alt="KiCad render of the back of the board with an engraving of Icarus" width="260" >}}The back, with art adapted from a 1588 Goltzius engraving{{< /fig >}}

## Problems

The 5V regulator dissipates 58% of its input power. I added thermal vias under it, but the junction temperature could still be a problem at full load. \
[WIP] Next is bring-up, then firmware.

## Takeaways and what I learned

* Look at reference layouts before placing the MOSFETs.
* Check which side of the chip the pins are on before routing.
* Check the back layer after adding signals.

