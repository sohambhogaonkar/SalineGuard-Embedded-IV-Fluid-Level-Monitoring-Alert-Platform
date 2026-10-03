# SalineGuard-Embedded-IV-Fluid-Level-Monitoring-Alert-Platform
# SalineGuard
### Embedded IV Fluid Level Monitoring & Alert Platform

> A compact embedded monitoring system designed to continuously track IV fluid levels and provide timely low-level alerts using load-cell-based sensing.

---

## 📌 Overview

**SalineGuard** is an embedded healthcare monitoring platform designed to monitor the remaining level of an IV saline/fluid container in real time.

The system uses a **load cell and HX711 precision amplifier** to measure the changing weight of the IV fluid container. A **PIC16F877A microcontroller** processes the sensor data, estimates the remaining fluid level, and displays the status on a **20×4 LCD**.

When the fluid level reaches a predefined critical threshold, the system activates an **audible alert**, providing an early indication that the IV container requires attention.

The project focuses on practical **embedded systems, sensor interfacing, real-time data processing, and healthcare automation**.

---

## 🎯 Objectives

- Develop a real-time IV fluid level monitoring system.
- Measure the changing weight of an IV fluid container using a load cell.
- Interface the load cell with the PIC16F877A through the HX711 amplifier.
- Estimate the remaining fluid level from measured weight.
- Display real-time monitoring information on an LCD.
- Generate an automated alert when the fluid reaches a critical level.
- Develop a low-cost prototype suitable for further healthcare-device development.

---

## ⚙️ System Architecture

```text
                    IV Fluid Container
                           │
                           ▼
                     ┌───────────┐
                     │ Load Cell │
                     └─────┬─────┘
                           │
                           ▼
                     ┌───────────┐
                     │   HX711   │
                     │ 24-bit ADC│
                     └─────┬─────┘
                           │
                           ▼
                    ┌─────────────┐
                    │ PIC16F877A  │
                    │ Microcontroller
                    └──────┬──────┘
                           │
                ┌──────────┴──────────┐
                ▼                     ▼
          ┌───────────┐         ┌──────────┐
          │ 20×4 LCD  │         │  Buzzer  │
          │ Monitoring│         │  Alert   │
          └───────────┘         └──────────┘
```

---

## 🔧 Hardware Components

| Component | Purpose |
|---|---|
| **PIC16F877A** | Main embedded controller |
| **HX711 Module** | High-resolution load-cell interface |
| **5 kg Load Cell** | Measures the weight of the IV container |
| **20×4 LCD** | Displays fluid level and system status |
| **Active Buzzer** | Provides low-level/critical-level alert |
| **LED Indicators** | Visual system status indication |
| **20 MHz Crystal** | Microcontroller clock source |
| **Capacitors & Resistors** | Power filtering and circuit support |
| **Breadboard / Wiring** | Prototype development |

---

## 🧠 Working Principle

The system determines the remaining IV fluid level indirectly by measuring the **weight of the fluid container**.

### 1. Load Measurement

The load cell experiences a small change in resistance when the weight of the IV container changes.

The load-cell output is extremely small, so it is amplified and digitized using the **HX711**.

### 2. Signal Processing

The HX711 provides the measured load information to the **PIC16F877A**, which processes the sensor readings.

### 3. Calibration

The system is calibrated using known reference weights to establish the relationship between the raw sensor output and actual load.

```text
Raw HX711 Reading
        ↓
Calibration
        ↓
Measured Weight
        ↓
Remaining Fluid Estimation
```

### 4. Level Estimation

As the IV fluid is consumed, the total weight of the container decreases.

The controller uses the measured weight to determine the approximate remaining fluid level.

### 5. User Display

The current measurement and system status are displayed on the **20×4 LCD**.

Example:

```text
SALINEGUARD
--------------------
Fluid:  420 mL
Level:   84%
Status:  NORMAL
--------------------
```

### 6. Alert System

When the measured fluid level falls below the predefined threshold, the system activates the buzzer.

Example:

```text
SALINEGUARD
--------------------
Fluid:   75 mL
Level:   LOW
Status:  ALERT!
--------------------
```

---

## 🚨 Alert Logic

The system uses configurable thresholds to determine the fluid status.

```text
             Measure Weight
                    │
                    ▼
          Calculate Fluid Level
                    │
          ┌─────────┴─────────┐
          │                   │
       Normal               Critical
          │                   │
          ▼                   ▼
      LCD Update         Activate Buzzer
```

The threshold values can be modified during calibration and testing according to the intended application.

---

## 📊 Key Features

### Real-Time Monitoring
Continuously monitors the changing weight of the IV container.

### Load-Cell Based Measurement
Uses physical weight measurement rather than optical estimation, enabling monitoring independent of the container's visual appearance.

### HX711 Sensor Interface
The HX711 provides high-resolution analog-to-digital conversion for the load-cell signal.

### LCD Visualization
Provides a local user interface for displaying measurements and system status.

### Automated Alert
Generates an audible warning when the fluid level reaches the configured critical threshold.

### Embedded Architecture
The core monitoring and decision-making functions are performed locally by the microcontroller.

### Calibration
The system includes a calibration stage to convert raw sensor readings into meaningful weight/level information.

---

## 🛠️ Software & Development Tools

- **Microcontroller:** PIC16F877A
- **Programming Language:** Embedded C
- **Development Environment:** MPLAB / compatible PIC development environment
- **Programmer:** PICkit
- **Microcontroller Clock:** 20 MHz
- **Hardware Prototyping:** Breadboard
- **Version Control:** Git & GitHub

---

## 📁 Repository Structure

```text
SalineGuard/
│
├── firmware/
│   ├── src/
│   ├── include/
│   └── README.md
│
├── hardware/
│   ├── circuit-diagram/
│   ├── block-diagram/
│   └── hardware-photos/
│
├── documentation/
│   ├── working-principle.md
│   ├── calibration.md
│   └── project-report.pdf
│
├── testing/
│   ├── test-results.md
│   └── test-photos/
│
├── datasheets/
│
├── README.md
└── LICENSE
```

---

## 🧪 Testing & Validation

The prototype will be evaluated through controlled tests using known loads and different fluid levels.

### Planned Tests

- Load-cell zero calibration
- Known-weight calibration
- Empty-container detection
- Full-container measurement
- Intermediate-level measurement
- LCD measurement verification
- Low-level threshold detection
- Buzzer activation
- Long-duration monitoring
- Measurement stability testing

Test results and observations will be documented in the `testing/` directory.

---

## 📈 Future Improvements

The current prototype establishes the core embedded monitoring functionality. Future versions could include:

- Wireless monitoring through Wi-Fi/Bluetooth
- Remote nurse-station notifications
- Mobile/web dashboard
- Multiple IV-line monitoring
- Battery backup
- Improved mechanical load-cell mounting
- Data logging
- Historical fluid-consumption analysis
- Automatic calibration assistance
- Improved enclosure and medical-device-oriented mechanical design

---

## ⚠️ Project Scope & Disclaimer

SalineGuard is an **academic/prototype embedded-systems project** developed for demonstrating sensor interfacing, real-time monitoring, and automated alert generation.

It is **not a certified medical device** and should not be used for clinical decision-making or patient care.

---

## 👨‍💻 Project

**SalineGuard — Embedded IV Fluid Level Monitoring & Alert Platform**

Developed as an embedded-systems project with a focus on:

- Embedded C
- PIC microcontrollers
- Sensor interfacing
- Load-cell measurement
- Real-time monitoring
- Human-machine interfaces
- Healthcare automation

---

## ⭐ Project Highlights

```text
PIC16F877A
     +
HX711
     +
Load Cell
     +
20×4 LCD
     +
Automated Alert
     ↓
Real-Time IV Fluid Monitoring
```

> **Measure. Monitor. Alert.**
>
> SalineGuard aims to demonstrate how low-cost embedded sensing can be applied to practical healthcare monitoring challenges.
