+++
title = "BLDC Motor Controller"
weight = 5
image = "esc-motor-test.jpg"
summary = "Spinning a brushless motor from an Arduino Uno through an ESC. Work in progress."
+++

<figure style="text-align: center;">
  <img src="esc-motor-test.jpg" alt="Brushless motor, ESC, LiPo battery and Arduino Uno on the bench" style="width: 700px; height: auto;">
  <figcaption>Bench setup: LiPo into the ESC, three phase wires to the motor, signal from the Uno</figcaption>
</figure>

This is a work in progress. The first step was getting a brushless motor to spin on the bench with an off-the-shelf ESC, before working on a controller of my own.

## Bench setup

* Brushless outrunner motor, taped to the bench
* ESC board with a bulk capacitor across the battery input
* LiPo battery through an XT60 connector
* Arduino Uno (ELEGOO) for the throttle signal

A brushless motor has no commutator, so something has to switch the three phases in sequence as the rotor turns. Here the ESC does that, and the Uno only tells it how much throttle to apply.

## Throttle signal

The ESC takes the same signal as a hobby servo: a pulse whose width sets the throttle, with 1000 µs as zero and 2000 µs as full. That means the Arduino Servo library can drive it directly.

```cpp
#include <Servo.h>

Servo esc; 
const int escPin = 9;


void setup(){
  esc.attach(escPin, 1000, 2000);

  esc.writeMicroseconds(1000);
  delay(2000);
}

void loop(){
  esc.writeMicroseconds(1150);
  delay(2000);

  esc.writeMicroseconds(1000);
  delay(2000);
}
```

The setup function holds zero throttle for two seconds so the ESC can arm. The loop then alternates between 15% throttle and stopped, two seconds each.

## Next

I'm learning the [STM32](/projects/stm32-bare-metal/) at the register level alongside this, starting with clocks and GPIO, then reading a throttle input with the ADC.
