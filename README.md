<h1 align="center">servo_90_degree</h1>

<p align="center">
  <b>Turning a servo toward the light with two analog sensors, on an STM32F429ZI</b>
</p>

<p align="center">
  <img alt="C" src="https://img.shields.io/badge/C-STM32%20HAL-A8B9CC?logo=c&logoColor=white">
  <img alt="STM32F429ZI" src="https://img.shields.io/badge/MCU-STM32F429ZI-03234B?logo=stmicroelectronics&logoColor=white">
  <img alt="STM32CubeIDE" src="https://img.shields.io/badge/IDE-STM32CubeIDE-03234B">
</p>

## Overview

Two analog sensors are read by ADC1 and ADC2, and a servo on TIM2 channel 1 turns toward the brighter
side. This is the control of the solar panel from [`diy.solarpanel`](https://github.com/alexpopova366/diy.solarpanel).
It comes as two small controller modules:

| Module | Behaviour |
|---|---|
| `Degree90` | Coarse: compares the two sensors and moves the servo to one of three positions (left, middle, right); two LEDs (PB0, PB7) show whether each sensor is above half scale |
| `Degree5` (active) | Fine: moves the PWM one step at a time and stops as soon as both sensors agree within a tolerance of 20 |

Both log their ADC values over USART3. `main.c` selects the module (`Degree5_ReadADCAndControlServo`).

## Hardware

| Part | Connection |
|---|---|
| STM32F429ZI (Nucleo-144) | host |
| Two analog sensors | ADC1, ADC2 |
| Servo, 5 V | TIM2 channel 1 (PWM) |
| Serial log | USART3 (ST-LINK virtual COM port) |

## Running it

Open `Servo_Kopie` in STM32CubeIDE, build, and flash.

```
servo_90_degree/
└── Servo_Kopie/
    ├── Core/Src/main.c, Degree5.c, Degree90.c
    ├── Core/Inc/Degree5.h, Degree90.h
    └── Servo_Kopie.ioc
```

## Author

**Aleksandra Popova**, RWTH Aachen University.
