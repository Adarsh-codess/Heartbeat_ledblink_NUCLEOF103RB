# 🔴 STM32 Heartbeat LED Blink — NUCLEO-F103RB

This project simulates a **heartbeat-style LED blinking pattern** using an **STM32 NUCLEO-F103RB microcontroller**.  
Instead of a constant ON/OFF blink, the LED mimics a rhythmic pulse — similar to a heartbeat — using timing variations.

---

## 🚀 Project Goal

The purpose of this project is to:

- Learn embedded C basics on STM32
- Get familiar with STM32CubeIDE workflow
- Understand GPIO control
- Practice timing and non-blocking delays

This is the first foundational embedded system project before moving toward **CAN bus communications**, **Autosar fundamentals**, and **real vehicle diagnostics systems.**

---

## 🧰 Hardware Used

| Component | Quantity | Notes |
|----------|----------|-------|
| STM32 NUCLEO-F103RB | 1 | Main MCU board |
| Onboard User LED (LD2) | 1 | Connected to **PA5** |
| USB Cable | 1 | Power + programming |
| Laptop/PC | 1 | Running STM32CubeIDE |

_No external resistors or breadboard needed for this version._

---

## 🛠 Software Tools Required

- **STM32CubeIDE**
- **STM32CubeMX**
- **Git (optional for version control)**
- **OpenOCD / ST-Link drivers (included with CubeIDE)**

---


