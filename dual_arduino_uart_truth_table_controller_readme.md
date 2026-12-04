# Dual-Arduino UART Truth-Table Controller

A two-microcontroller embedded systems project built with two **Arduino Uno** boards communicating over hardware UART (`Serial`). The **Sender** board reads four active-low pushbuttons (`A`, `B`, `C`, `D`) and transmits single-character state commands at `9600` baud to the **Receiver** board, which updates four indicator LEDs (`S`, `L`, `R`, `M`) according to a predefined combinational truth table.

---

## Table of Contents

1. [System Overview](#system-overview)
2. [Hardware Components](#hardware-components)
3. [Pinout & Wiring Guide](#pinout--wiring-guide)
4. [Communication Protocol & Truth Table](#communication-protocol--truth-table)
5. [Repository Structure](#repository-structure)
6. [Setup & Simulation Instructions](#setup--simulation-instructions)
7. [Verification & Test Results](#verification--test-results)
8. [Design Notes & Simulator Considerations](#design-notes--simulator-considerations)

---

## System Overview

The system separates input acquisition from output actuation across two independent Arduino Uno boards:

* **Board 1 (Sender):** Monitors four momentary pushbuttons (`A`–`D`) configured with internal pull-up resistors (`INPUT_PULLUP`). On a fresh button press (`HIGH` $\rightarrow$ `LOW` edge transition), it transmits the corresponding ASCII character (`'A'`, `'B'`, `'C'`, or `'D'`) once over UART and applies an $80\text{ ms}$ debounce delay.
* **Board 2 (Receiver):** Initializes all four output LEDs (`S`, `L`, `R`, `M`) to the default `State 'A'` (`0, 0, 0, 0`) on boot and continuously polls `Serial.available()`. Whenever a valid command byte arrives, `applyState()` switches the four digital outputs to match the truth table.

---

## Hardware Components

| Quantity | Component | Purpose |
| :--- | :--- | :--- |
| 2 | Arduino Uno R3 | Sender MCU (Board 1) and Receiver MCU (Board 2) |
| 4 | Momentary Pushbuttons | State triggers `A`, `B`, `C`, and `D` on Board 1 |
| 4 | LEDs (Red, Green, Blue, Yellow) | State outputs `S`, `L`, `R`, and `M` on Board 2 |
| 4 | Resistors ($220\,\Omega$ – $2.2\text{ k}\Omega$) | Current-limiting series resistors for each LED |
| — | Jumper Wires | Cross-wired UART (`TX`/`RX`), shared `GND`, and I/O connections |

---

## Pinout & Wiring Guide

### 1. Inter-Board Serial & Ground Connections

> **Important:** Hardware UART lines must be cross-wired (`TX` to `RX`), and both boards must share a common `GND` reference so logic levels are read reliably.

| Board 1 (Sender) | Board 2 (Receiver) | Signal Function |
| :--- | :--- | :--- |
| `TX` (Digital Pin `1`) | `RX` (Digital Pin `0`) | Serial data from Sender to Receiver |
| `RX` (Digital Pin `0`) | `TX` (Digital Pin `1`) | Return serial line (reserved) |
| `GND` | `GND` | Common ground reference |

### 2. Board 1 (Sender) — Pushbutton Inputs

Each button is wired between its assigned digital pin and `GND` (active-low logic using `INPUT_PULLUP`):

| Button Label | Arduino Pin | Pin Mode | Active State |
| :--- | :--- | :--- | :--- |
| Button `A` | Digital Pin `2` | `INPUT_PULLUP` | `LOW` when pressed |
| Button `B` | Digital Pin `3` | `INPUT_PULLUP` | `LOW` when pressed |
| Button `C` | Digital Pin `4` | `INPUT_PULLUP` | `LOW` when pressed |
| Button `D` | Digital Pin `5` | `INPUT_PULLUP` | `LOW` when pressed |

### 3. Board 2 (Receiver) — LED Outputs

Each digital output pin connects through a current-limiting resistor to the LED's **anode** (bent leg), while all four LED **cathodes** (straight legs) connect to `GND`:

| Output Label | LED Color | Arduino Pin | Series Resistor | Cathode Connection |
| :--- | :--- | :--- | :--- | :--- |
| `S` | Red | Digital Pin `8` | $220\,\Omega$ – $2.2\text{ k}\Omega$ | `GND` |
| `L` | Green | Digital Pin `9` | $220\,\Omega$ – $2.2\text{ k}\Omega$ | `GND` |
| `R` | Blue | Digital Pin `10` | $220\,\Omega$ – $2.2\text{ k}\Omega$ | `GND` |
| `M` | Yellow | Digital Pin `11` | $220\,\Omega$ – $2.2\text{ k}\Omega$ | `GND` |

---

## Communication Protocol & Truth Table

* **Baud Rate:** `9600 bps` (`8-N-1` standard Arduino `Serial` frame)
* **Payload Format:** Single ASCII byte (`'A'`, `'B'`, `'C'`, or `'D'`) sent once per button press

| Input Button | UART Byte | `S` (Pin 8) | `L` (Pin 9) | `R` (Pin 10) | `M` (Pin 11) | Active LEDs |
| :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **A** | `'A'` | `0` (`LOW`) | `0` (`LOW`) | `0` (`LOW`) | `0` (`LOW`) | None (All OFF) |
| **B** | `'B'` | `0` (`LOW`) | `1` (`HIGH`) | `0` (`LOW`) | `1` (`HIGH`) | `L`, `M` |
| **C** | `'C'` | `1` (`HIGH`) | `0` (`LOW`) | `1` (`HIGH`) | `1` (`HIGH`) | `S`, `R`, `M` |
| **D** | `'D'` | `1` (`HIGH`) | `1` (`HIGH`) | `1` (`HIGH`) | `0` (`LOW`) | `S`, `L`, `R` |

---

## Repository Structure

```text
dual-arduino-truth-table/
├── README.md                  # Project documentation, wiring, and truth table
├── sender/
│   └── sender.ino             # Firmware for Board 1 (button scanning & UART TX)
├── receiver/
│   └── receiver.ino           # Firmware for Board 2 (UART RX & LED state driver)
└── media/
    ├── circuit-overview.png   # Full two-board schematic/wiring capture
    └── truth-table-test.mp4   # Simulation recording verifying states A–D
```

---

## Setup & Simulation Instructions

### Running in Tinkercad Circuits

1. Open **Tinkercad Circuits** and recreate the wiring shown in the [Pinout & Wiring Guide](#pinout--wiring-guide).
2. Select **Board 1 (Sender)**, open the **Code** panel, switch the editor mode from *Blocks* to **Text**, and paste the contents of `sender/sender.ino`.
3. Select **Board 2 (Receiver)** in the workspace or code-editor board dropdown, switch to **Text** mode, and paste the contents of `receiver/receiver.ino`.
4. Click **Start Simulation**.
5. Confirm all four LEDs start **OFF** (`State A`), then press buttons `A`, `B`, `C`, and `D` on Board 1 to verify each output combination on Board 2.

### Running on Physical Hardware

1. Disconnect the jumper wires on digital pins `0` (`RX`) and `1` (`TX`) before uploading sketches via USB so the USB-to-Serial programmer does not contend with the inter-board UART lines.
2. Upload `sender/sender.ino` to Board 1 and `receiver/receiver.ino` to Board 2 using the Arduino IDE (`9600` baud).
3. Reconnect `TX` $\leftrightarrow$ `RX` and shared `GND`, then power both boards.

---

## Verification & Test Results

| Test Case | Trigger Action | Expected (`S, L, R, M`) | Observed (`S, L, R, M`) | Status |
| :--- | :--- | :---: | :---: | :---: |
| Power-On Reset | Start simulation / boot | `0, 0, 0, 0` | `0, 0, 0, 0` | Pass |
| State `B` | Press Button `B` (Pin 3) | `0, 1, 0, 1` | `0, 1, 0, 1` | Pass |
| State `C` | Press Button `C` (Pin 4) | `1, 0, 1, 1` | `1, 0, 1, 1` | Pass |
| State `D` | Press Button `D` (Pin 5) | `1, 1, 1, 0` | `1, 1, 1, 0` | Pass |
| State `A` | Press Button `A` (Pin 2) | `0, 0, 0, 0` | `0, 0, 0, 0` | Pass |

---

## Design Notes & Simulator Considerations

* **Edge-Triggered Transmission:** Comparing `lastState` (`HIGH`) with `currentState` (`LOW`) ensures each button press sends exactly one byte rather than flooding the UART buffer while a button is held down.
* **Simulator Selection (Tinkercad vs. Wokwi):** Multi-MCU simulation in Wokwi supports ESP32-family boards only and ignores secondary AVR/Arduino Uno instances. **Tinkercad Circuits** was used so both Arduino Uno boards execute their respective sketches concurrently in real time.