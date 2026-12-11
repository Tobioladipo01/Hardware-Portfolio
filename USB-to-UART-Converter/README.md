# USB-to-UART Converter

A simple 2-layer USB-to-UART converter built around the CP2102 bridge IC, used for programming and debugging microcontrollers over a serial connection.

---

## Key features

- 2-layer PCB built around the **CP2102** USB-to-UART bridge IC
- Powered from the USB 5V supply
- UART TX and RX lines for connecting to target microcontrollers, with USB differential data lines (D+/D-) to the computer
- **TVS diodes** for ESD and transient protection
- **Decoupling capacitors** for supply stability

---

## Overview

| | |
|---|---|
| **Bridge IC** | CP2102 |
| **Board** | 2-layer PCB |
| **Power** | USB 5V |
| **Protection** | TVS diodes, decoupling capacitors |
| **Design tool** | Altium Designer |

---

## About this project

This was the first board I designed, and it is where I learned the basics of hardware design: schematic capture, component selection, powering a board from USB and PCB layout. It was also my first time working with an integrated bridge IC, where one chip handles USB communication and serial conversion.

---

## Design

The CP2102 connects to the computer over USB through differential data lines (D+/D-) and exposes UART TX and RX lines to the target microcontroller. The board is powered from the USB 5V supply.

### Protection and supply

- **TVS diodes** protect against ESD and transients.
- **Decoupling capacitors** stabilize the CP2102's supply.

---

## Tools

- Altium Designer for schematic capture and PCB layout
