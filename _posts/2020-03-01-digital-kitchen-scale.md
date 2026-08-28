---
layout: post
title: Basys 3 FPGA Development Board Digital Kitchen Scale
subtitle: Computer Design & Assembly Language Programming • Feb -
category: Academic Project
---

This project was a digital kitchen scale featuring a unit swap and zero function. 

The scale worked by interpreting analog signals from a load cell sensor using a breakout board and Arduino. The Arduino sent digital data to the Basys 3 board for further processing. The reading was then displayed in either grams or ounces on the seven-segment display of the Basys 3. A button and switch on the Basys3 activated the zero and unit swap functions respectively. 

The kitchen scale functions were written in C and compiled to machine code. The program ran on a RISC-V processor that was built in Vivado Design Suite during Dr. Amin Malek's course on Computer Design & Assembly Language Programming (Cal Poly, Spring 2020). 

## Featured Skills
* C programming
* SystemVerilog

## Hardware and Software Components
* Vivado
* Basys 3
* Arduino
* Load cell sensor + ACC

## Credits
**Drew E.** - Scale hardware & physical setup, Arduino interface, hardware diagram, video demo

**Helen Zhang** - SystemVerilog and C code for scale functions, software diagram

### References
The Arduino code was modified from [aGuegu's Arguino Library Collection](https://github.com/aguegu/ardulibs/tree/master/hx711) which was provided by the seller of the analog-to-digital converter that came with the load cell sensor. 

The wrapper files used to make the Otter Arch 1.7 were modified from the files provided in Dr. Amin Malek's Computer Design & Assembly Language Programming in academic year 2019-2020.

