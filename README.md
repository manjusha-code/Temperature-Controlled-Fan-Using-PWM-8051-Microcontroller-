# 🌡️ Temperature-Controlled Fan Using PWM (8051 Microcontroller)

![Language](https://img.shields.io/badge/Language-8051%20Assembly-blue)
![MCU](https://img.shields.io/badge/MCU-AT89C51-orange)
![IDE](https://img.shields.io/badge/IDE-Keil%20%C2%B5Vision-green)
![Sensor](https://img.shields.io/badge/Sensor-LM35-red)
![ADC](https://img.shields.io/badge/ADC-ADC0804-purple)

An embedded system that **automatically controls the speed of a DC fan based on ambient temperature**. An **LM35** sensor measures temperature, an **ADC0804** digitizes it, and an **AT89C51 (8051)** programmed in **Assembly** averages the readings and drives the fan through a **ULN2003A** using PWM.

> B.Tech micro project, Department of Electronics & Communication Engineering,
> Rajagiri School of Engineering & Technology (Autonomous), Kochi.
> Guide: **Dr. Tressa Micheal**

---

## 📑 Table of Contents
- [Features](#-features)
- [Components Required](#-components-required)
- [Block Diagram](#-block-diagram)
- [Working Principle](#-working-principle)
- [Pin Connections](#-pin-connections)
- [Control Logic & Thresholds](#-control-logic--thresholds)
- [Algorithm](#-algorithm)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [Results](#-results)
- [Future Scope](#-future-scope)
- [Team](#-team)
- [References](#-references)

---

## ✨ Features
- Real-time temperature sensing with the **LM35** (10 mV/°C)
- 8-bit analog-to-digital conversion with the **ADC0804**
- **ADC averaging** (4 samples) to reduce noise
- **Three-state fan control:** OFF, 50% PWM, and FULL ON
- **Threshold-based control** for stable fan behavior
- **ADC timeout protection** so the program never hangs if the ADC fails to respond
- Written entirely in **8051 Assembly**
- Low-cost and energy-efficient: the fan runs only when needed

---

## 🧰 Components Required

| Component | Qty | Purpose |
|-----------|-----|---------|
| AT89C51 (8051) microcontroller | 1 | Main controller |
| LM35 temperature sensor | 1 | Temperature sensing |
| ADC0804 | 1 | Analog-to-digital converter |
| ULN2003A driver IC | 1 | Fan driver (MCU can't supply enough current) |
| 5 V DC fan | 1 | Cooling load |
| 11.0592 MHz crystal + 2 capacitors | 1 set | Clock source |
| 10 kΩ resistor + capacitor | 1 set | ADC0804 clock (CLK R / CLK IN) |
| Resistors, breadboard, jumper wires | – | Connections |
| 5 V power supply | 1 | Power |

---

## 🗺️ Block Diagram

```
┌──────────────┐    ┌──────────┐    ┌────────────────┐    ┌────────────┐    ┌────────┐
│ LM35 Temp.   │───▶│ ADC0804  │───▶│ 8051           │───▶│ PWM Signal │───▶│ DC Fan │
│ Sensor       │    │          │    │ Microcontroller│    │ (via ULN2003A)│  │        │
└──────────────┘    └──────────┘    └────────────────┘    └────────────┘    └────────┘
```

---

## ⚙️ Working Principle

1. The **LM35** outputs an analog voltage proportional to temperature (10 mV/°C).
2. The **ADC0804** (5 V reference) converts it into an 8-bit digital value. One ADC step is about 19.5 mV, or roughly 1.95 °C.
3. The **8051** takes 4 ADC samples and averages them.
4. The averaged value is compared with preset thresholds.
5. The MCU sets the fan to **OFF**, **50% PWM**, or **FULL ON**, driven through the **ULN2003A**.

---

## 🔌 Pin Connections

| 8051 Pin | Connected To | Function |
|----------|--------------|----------|
| P1.0 – P1.7 | ADC0804 D0–D7 | 8-bit ADC data |
| P3.5 | ADC0804 `WR` | Start conversion |
| P3.6 | ADC0804 `RD` | Read data |
| P3.7 | ADC0804 `INTR` | End-of-conversion (active LOW) |
| P2.0 | ULN2003A input | Fan control (PWM) |
| VCC / GND | +5 V / GND | Power |

**LM35:** `Vcc → +5 V`, `GND → GND`, `Vout → ADC0804 Pin 6 (Vin+)`

---

## 📊 Control Logic & Thresholds

The ADC value is the average of 4 readings.

| ADC Value | Approx. Temperature | Fan State |
|-----------|--------------------|-----------|
| < 17 | below ~33 °C | **OFF** |
| 17 – 23 | ~33 – 47 °C | **50% PWM** |
| ≥ 24 | ~47 °C and above | **FULL ON** |

- **PWM:** 50% duty cycle, produced by toggling the fan pin on alternate counts of a 100-step loop (3 ms per step).
- **Averaging:** 4 samples are summed and divided by 4 (two right-rotates).
- **Timeout:** if the ADC's `INTR` doesn't go LOW within ~200 ms, the read returns 0 safely.

---

## 🧮 Algorithm

1. Start; configure Port 1 as input and set `WR`, `RD` HIGH (idle)
2. Keep the fan OFF at startup
3. Read the ADC 4 times (trigger, wait for `INTR` LOW, read data) and average
4. Compare the average with the thresholds:
   - `< 17` → Fan OFF
   - `≥ 24` → Fan FULL ON
   - otherwise → 50% PWM
5. Repeat the PWM window, then go back to sampling (continuous loop)

---

## 📁 Project Structure

```
├── src/
│   └── fan_control.asm       # Assembly source (Keil µVision)
├── hex/
│   └── fan_control.hex       # Compiled HEX file
├── images/
│   ├── block_diagram.png
│   ├── circuit_diagram.jpg
│   └── hardware_demo.jpg
├── docs/
│   └── Project_Report.pdf    # Full project report
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites
- [Keil µVision](https://www.keil.com/demo/eval/c51.htm) (C51 toolchain)
- Proteus (optional, for simulation) or an AT89C51 programmer for hardware

### Build & Run
```bash
git clone https://github.com/<your-username>/Temperature-Controlled-Fan-Using-PWM-8051-Microcontroller.git
```
1. Open Keil µVision and create a new project for **AT89C51**.
2. Add `src/fan_control.asm` to the project.
3. Enable **Create HEX File** under *Options for Target → Output*.
4. Build with `F7`.
5. Load the HEX file into Proteus or flash it to the microcontroller.

**Clock:** 11.0592 MHz crystal (the delay routines are timed for this frequency).

---

## ✅ Results

| Temperature Condition | Fan Behavior |
|-----------------------|--------------|
| Low | Fan remains OFF |
| Medium | Fan runs at moderate speed (PWM) |
| High | Fan runs at full speed |

ADC averaging and threshold-based control gave **stable performance** with reduced fluctuation in fan speed.

---

## 🔮 Future Scope
- 16×2 LCD to display temperature and fan state
- More PWM speed levels for finer, proportional control
- Adjustable thresholds via push buttons
- IoT monitoring (ESP8266 / ESP32)
- Smart home and automatic climate-control integration

---


---

## 📚 References
- AT89C51 Datasheet
- LM35 Datasheet
- ADC0804 Datasheet
- *The 8051 Microcontroller and Embedded Systems*, Muhammad Ali Mazidi

---

⭐ If you found this project useful, please give it a star!
