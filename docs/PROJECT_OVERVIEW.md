# SalineGuard — Project Overview

## Problem Statement

Monitoring the remaining fluid in an IV saline container is an important task during infusion. Manual monitoring can require frequent visual checks and may not provide an early indication when the fluid level becomes critically low.

SalineGuard aims to provide an embedded solution for continuously monitoring the fluid level of an IV container and generating an alert when the level reaches a predefined threshold.

## Proposed Solution

SalineGuard uses a load-cell-based measurement system to determine the changing weight of the IV fluid container.

The load cell is interfaced with the HX711 precision ADC, which provides the measured signal to the PIC16F877A microcontroller.

The microcontroller processes the measurement, estimates the remaining fluid level, displays the information on a 20×4 LCD, and activates an audible alert when the fluid level reaches the configured critical threshold.

## Core Hardware

- PIC16F877A microcontroller
- HX711 load-cell amplifier
- 5 kg load cell
- 20×4 LCD
- Active buzzer
- 20 MHz crystal oscillator
- Supporting resistors and capacitors

## System Flow

```text
IV Fluid Container
        ↓
    Load Cell
        ↓
      HX711
        ↓
   PIC16F877A
        ↓
 ┌──────┴──────┐
 ↓             ↓
LCD          Buzzer
Display       Alert

```
Development Goals
1. Interface the load cell with the HX711.
2. Establish reliable sensor calibration.
3. Interface the HX711 with the PIC16F877A.
4. Display measured values on the LCD.
5. Convert measured weight into an estimated fluid level.
6. Implement configurable low-level alert logic.
7. Validate the system through controlled testing.
   
Project Status
Current Stage: Prototype Development

The project is currently being developed and tested incrementally. Hardware integration, calibration, firmware, and testing documentation will be added to the repository as development progresses.

Disclaimer
SalineGuard is an academic/prototype embedded-systems project and is not a certified medical device. It is not intended for clinical decision-making or direct patient-care use.
