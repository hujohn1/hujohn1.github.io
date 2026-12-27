+++
title = "Miniature Cycloidal Drive"
summary = "19:1 cycloidal gearbox, 3D printed in PLA."
date = "2026-01-01"
weight = 4
cover = "cycloidal-real.jpg"
cad = "cycloidal-cad-home.png"
image = "cyclo-layout.png"
description = "Miniature 19:1 cycloidal gearbox designed in Fusion 360 and 3D printed in PLA, with how the eccentric, lobes and ring pins set the ratio."
period = "January – March 2026"
role = "Solo project"
status = "Printed; torque and backlash testing in progress"
tools = ["Fusion 360", "3D printing (PLA)"]
+++

I came across a video about cycloidal drives and couldn't stop thinking about the mechanism. A disk that wobbles instead of spins, and somehow you get a huge reduction out of it in one stage? I could follow the explanation but I didn't have any real intuition for *why* it works, so what better way to get it than to design and print one myself.

## How it works (or how I finally understood it)

The part that took me the longest to get was **eccentricity**. The cycloidal disk isn't mounted on the input shaft's center. It sits on an eccentric bearing, offset by a small distance *e*, so as the input spins the disk doesn't rotate so much as wobble around inside a ring of pins.

{{< fig src="cyclo-layout.png" alt="Cycloidal disk, ring pins and output pins" width="360" >}}Gray: cycloidal disk. Yellow: ring pins. Green: output pins.{{< /fig >}}

The trick is that the disk has one fewer lobe than there are ring pins. For a 19:1 ratio that's 19 lobes against 20 pins. Every full turn of the input, the disk rolls around the ring and ends up exactly one lobe behind where it started, so it turns backwards by 1/19 of a revolution.

**ratio = lobes / (pins − lobes) = 19 / (20 − 19) = 19**

Getting that motion out is the other clever bit. The output disk has pins that poke through holes in the cycloidal disk, and those holes are oversized by exactly 2*e*. The wobble gets absorbed by the slop in the holes and only the slow rotation makes it to the output.

## CAD

Drawing a trochoidal curve by hand in Fusion 360 was not happening, so I used woodenCaliper's open-source [CycloidalDrive](https://github.com/woodenCaliper/CycloidalDrive) Fusion 360 script to generate the profile. You give it the ratio, the eccentric amount, and the ring pin diameter and pitch diameter, and it plots the curve as a spline.

{{< fig src="script-params.png" alt="Script parameters: ratio, eccentric amount, ring pin diameter, pitch diameter" width="300" >}}The five parameters that define the disk{{< /fig >}}

It can also draw the center bearing hole and the output pin holes, which is where the 2*e* rule comes in.

{{< fig src="script-output-disk.png" alt="Script options for the center hole and output disk pins" width="300" >}}Center hole and output disk options{{< /fig >}}

From there I built the housing, input shaft and output disk around it.

{{< fig src="cycloidaldrivecad.png" alt="Fusion 360 drawing of the cycloidal drive: front, side and isometric views with dimensions" width="700" >}}Fusion 360 drawing{{< /fig >}}

## Dimensions

| Parameter | Value |
|---|---|
| Reduction ratio | 19:1 |
| Disk lobes | 19 |
| Ring pins | 20 |
| Body diameter | 41 mm |
| Body thickness | 9 mm |

## Hardware

Everything is printed in PLA, with cheap AliExpress ball bearings for the eccentric and the output.

## Problems

[WIP] Bench testing torque and backlash is still in progress. PLA is not exactly famous for its stiffness, so I'm curious how much the plastic flexes under load versus how much backlash comes from the print tolerances.

## Takeaways and what I learned

* Eccentricity is the whole game. Once *e* clicked, the rest of the geometry fell out of it.
* Don't reinvent the curve. A good script saved me hours of fighting splines.

That's all from me! See you next time
