---
layout: post
title: STM32 Nucleo Board Tea Thermometer
subtitle: Microcontroller-Based Systems Design • Nov -
category: Academic Project
---

<!-- ## Summary -->
We programmed an STM32 Nucleo Development Board to read the temperature of a cooling cup of tea off of a 1-Wire digital thermometer. To demonstrate remote control, the board transmitted the temperature to another board which handled the user interface. 

The user selected their preferred type of tea using a keypad to set the target water temperature. An LCD updated the user with the current water temperature, and LEDs alerted the user when the water reached the optimal temperature to start steeping the tea. A set of LEDs also indicated when the tea had reached a safe drinking temperature.

## Featured Skills & Concepts
* C Microcontroller Programming
* Communication protocols (1-Wire, UART)
* Operating test equipment

## Hardware & Software Components
* X-DST-S3C Water-Resistant Digital Temperature Sensor
* STM32 Nucleo Development Board (STM32L47xxx Microcontroller)
* Keypad
* Character LCD
* Oscilloscope (Timing specification & Troublshooting)
* STM32CubeIDE

## Credits
**Justin B.** - Wiring, presentation, final report

**Dillon R.** - UART, peripheral code, provided additional hardware

**Helen Zhang** - Implemented 1-Wire protocol, temperature sensor code, UART, diagrams

### References
* [Digital Temperature Probe Features](https://www.controlbyweb.com/accessories/temperature_sensor.html)
* [DS18B20 1-Wire Digital Thermometer Datasheet](https://datasheets.maximintegrated.com/en/ds/DS18B20.pdf)
* [Keypad Data Sheet](https://www.mouser.com/datasheet/2/813/sparkfun_keypad-1359209.pdf)
* [LCD Data Sheet](https://www.mouser.com/datasheet/2/291/NHD_0216HZ_FSW_FBW_33V3C-2953268.pdf)
* [Nucleo-L4A6ZG Data Sheet](https://www.st.com/resource/en/datasheet/stm32l4a6zg.pdf)
* [STM32L476RG Datasheet](https://www.st.com/resource/en/datasheet/stm32l4a6zg.pdf)
* [STM32 MCU Reference Manual](https://www.st.com/resource/en/reference_manual/rm0351-stm32l47xxx-stm32l48xxx-stm32l49xxx-and-stm32l4axxx-advanced-armbased-32bit-mcus-stmicroelectronics.pdf)
