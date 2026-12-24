+++
title = "Bare-Metal STM32"
weight = 6
image = "clock-tree.png"
summary = "Register-level C on the STM32F767 and STM32L412: GPIO, PLL and clocks."
+++

<figure style="text-align: center;">
  <img src="clock-tree.png" alt="Clock path from the 16 MHz HSI oscillator through the PLL to an 80 MHz system clock" style="width: 700px; height: auto;">
  <figcaption>Clock path on the STM32L412: 16 MHz internal oscillator to an 80 MHz system clock</figcaption>
</figure>

These are my exercises for learning the STM32 by writing to the registers directly from the reference manual, instead of calling the HAL. CubeMX generates the project and the CMake files, and I write main.c myself. The code is on [GitHub](https://github.com/hujohn1/stm32-tutorials).

## GPIO on the STM32F767

The first program drives an LED on PD3. Even that takes three steps: enable the clock to port D in RCC, set the pin to output mode in MODER, then write the bit in ODR. Skip the clock enable and the writes to the port do nothing.

```c
RCC->AHB1ENR |= 0x00000008; // Reset and clock control
// GPIODEN=1 peripheral clock reg  
GPIOD->MODER |= 0x00000040; //port mode registermoder3=01
```

## Clocks on the STM32L412

The second one runs on a NUCLEO-L412KB and moves the system clock from the internal oscillator to the PLL. With M = 2, N = 20 and R = 2, the 16 MHz HSI becomes 16 / 2 × 20 / 2 = 80 MHz.

The order matters more than the math:

1. Switch to HSI, so the core isn't running from the PLL while it changes.
2. Turn the PLL off and wait for PLLRDY to clear.
3. Write M, N and R to PLLCFGR, then turn the PLL back on and wait for lock.
4. Set voltage Range 1 and 4 flash wait states, since the flash can't keep up at 80 MHz without them.
5. Select the PLL as the system clock and wait for the hardware to confirm it.

```c
RCC->PLLCFGR = 0x01001412;
//PLL settings
//N by 0010100 [14:8]
//R by 00 [26:25]
//REN by 1 [24]
//M by 001 [6:4]
//N by 20, r BY 2, m BY 2, enable R output, HSI16 SRC
RCC->CR |= RCC_CR_PLLON;
while((RCC->CR & RCC_CR_PLLRDY) == 0){}
```

It then turns on the onboard LED on PB3.

## In progress

* ADC: single conversions of a throttle input on PA7
* External interrupts through EXTI and the NVIC
