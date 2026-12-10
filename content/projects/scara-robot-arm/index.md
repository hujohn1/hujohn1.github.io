+++
title = "SCARA Robot Arm"
weight = 1
image = "scaraarmv0.jpeg"
summary = "Belt-driven SCARA arm, NEMA 17 steppers, lead-screw Z axis."
+++

<figure style="text-align: center;">
  <img src="scaracadv0.png" alt="SCARA arm CAD assembly" style="width: 700px; height: auto;">
  <figcaption>V0 assembly</figcaption>
</figure>

A SCARA (Selective Compliance Assembly Robot Arm) has two revolute joints in the horizontal plane and a prismatic Z axis, which makes it rigid vertically and compliant laterally. That combination is why it's the standard for pick-and-place. I set out to build a small-scale version to work through the full stack: mechanical design, drivetrain, electronics and firmware.

## Concept

I started from hand sketches to settle the overall architecture: a vertical column carrying the Z axis, the arm cantilevered off a carriage, a belt drive up to the joint, and the power supply housed in the base. The second sheet works through the joint stack-up and the hardware list.

<figure style="text-align: center;">
  <img src="scarapaper.jpg" alt="Hand sketches of the arm and joint stack" style="width: 450px; height: auto;">
  <figcaption>Initial sketches, with the thrust bearings (TB) called out in the joint stack</figcaption>
</figure>

## Joint design

<figure style="text-align: center;">
  <img src="scarasectionview.png" alt="Section view through the column, carriage and joint" style="width: 700px; height: auto;">
  <figcaption>Section view: lead screw on the left, belt-driven joint on the right</figcaption>
</figure>

Because the arm is cantilevered, the joint carries an overturning moment in addition to rotation. A bore in PLA would wear and allow the link to droop, and a radial bearing on its own is poorly suited to that loading. Each joint instead uses a pair of 4 × 10 mm thrust ball bearings, one on each face of the link, clamped on a stainless steel shoulder screw that acts as the axle. The preload between the two bearings takes out vertical play while letting the link rotate freely.

## Drivetrain

The joint is driven from a NEMA 17 through a GT2 timing belt. I set the center distance so the drive closes on a standard 250 mm GT2 belt rather than a custom length.

The Z axis runs on a linear rail and is driven by a second NEMA 17 through a lead screw and flexible coupler. A lead screw is slower than a belt, but it is non-backdrivable, so the arm holds its height without power.

## Electronics

* Arduino Uno with a CNC shield and stepper drivers
* NEMA 17 steppers on the Z axis and joint, and a pancake NEMA 17 on the arm
* Mean Well LRS-200 24 V supply with an IEC C14 inlet
* KW11-3Z roller lever limit switches for homing

## Firmware

I wrote a small stepper class rather than using a library, structured so that nothing blocks. Each motor tracks its remaining steps and the time of its last step, and the main loop polls every motor each pass. This lets the joint and the Z axis move simultaneously.

```cpp
void StepperMotor::updateStepper(unsigned long currentMicros){
  if(stepsRemaining <= 0){
    return;
  }
  unsigned long timeForNextStep = currentMicros - lastStepTime;
  if(timeForNextStep > stepDelay){
    pulseStep();
    lastStepTime = currentMicros;
    stepsRemaining--;
  }
}
```

For bring-up, motion is commanded over serial: 1 and 2 rotate the shoulder one motor revolution in either direction, and 3 and 4 jog the Z axis.

The limit switches are wired normally closed (COM to ground, NC to an input with the internal pull-up), so a broken wire reads as triggered and the axis fails safe.

## Build

<figure style="text-align: center;">
  <img src="scaraarmv0.jpeg" alt="Printed SCARA arm on the bench" style="width: 700px; height: auto;">
  <figcaption>V0 on the bench</figcaption>
</figure>

All structural parts are printed in PLA. It took a few iterations on hole tolerances before the bearings and fasteners seated correctly.

## Next steps

* Homing routine using the limit switches
* Inverse kinematics, so the arm can be commanded in Cartesian coordinates instead of step counts
