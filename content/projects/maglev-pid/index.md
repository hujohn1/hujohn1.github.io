+++
title = "MagLev PID Controller"
weight = 4
image = "block-diagram.png"
summary = "PID control of a levitated ball in LabVIEW, 4 ms loop, ±10 V output."
+++

<figure style="text-align: center;">
  <img src="block-diagram.png" alt="LabVIEW block diagram of the maglev control loop" style="width: 700px; height: auto;">
  <figcaption>Block diagram: read the sensor, run the PID, drive the coil</figcaption>
</figure>

This was my final project for ME 344 (Control Systems) at Duke in Fall 2026, done with Suhayb Ali and Mac Brooks. We used an electromagnet and a PID controller to float a ball in the air.

The write-up is also on [GitHub](https://github.com/hujohn1/maglev-pid-controller). The LabVIEW files aren't posted because this was a class project.

## Why it needs a controller

The magnet pulls harder as the ball gets closer, so there is only one height where the pull balances gravity. Any disturbance away from that height grows: the ball either snaps to the magnet or falls.

The force balance on the ball is m·x'' = m·g − k·i²/x², where x is the distance to the magnet and i is the coil current. We linearized it around the equilibrium height x0, which gives poles at ±sqrt(2g/x0). The positive one confirms that the ball is open-loop unstable.

## Hardware

* Feedback Instruments maglev unit, with a light sensor for the ball position
* PCI-6221 DAQ card
* LabVIEW with DAQmx

To convert position to sensor voltage, we held an index card at four known distances, recorded the voltages and fit a line. That gave about 0.215 V/mm.

## Control loop

Each pass reads the ball position, compares it to the setpoint, and writes a correction to the coil, clamped to ±10 V. The loop repeats about every 4 ms. When the VI stops, it writes 0 V so the coil isn't left on.

<figure style="text-align: center;">
  <img src="front-panel.png" alt="LabVIEW front panel with setpoint and PID gain controls" style="width: 700px; height: auto;">
  <figcaption>Front panel, with the setpoint on the left and the gains in the middle</figcaption>
</figure>

## Tuning

We tuned by hand, one term at a time:

* **Proportional:** stepped by 0.3 to find the range that kept the ball up, then took the middle, -3.4.
* **Integral:** added a small amount to reduce the steady-state error while staying inside ±10 V.
* **Derivative:** added last to damp the oscillation.

## Results

We tested constant, sine, square and random setpoints. The ball followed the constant, sine and random ones well. The square wave was the hard one, since the setpoint jumps instantly, and it only tracked at small amplitudes. There are no plots because our data didn't export correctly.

## What we'd change

* Try a lead-lag controller for the square wave
* Run finer gain sweeps
