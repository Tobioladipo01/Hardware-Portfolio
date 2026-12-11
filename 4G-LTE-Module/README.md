# 4G LTE Communication Module

A compact 4-layer 4G LTE module built around the EG195U integrated LTE IC. It provides internet connectivity to other electronics over SPI/UART, with dual SIM support, USB, and separate antenna paths for cellular and Bluetooth/Wi-Fi.

The module is currently being integrated into an IoT gateway device to provide internet connectivity and enable data upload to the cloud.

---

## Key features

- 4-layer PCB built around the **EG195U** 4G LTE IC
- **Dual SIM** support (SIM1 and SIM2)
- **SPI / UART** host interface through a Picoblade connector
- **USB** interface
- Separate antenna paths: main cellular antenna and a Bluetooth/Wi-Fi antenna
- Power stage from a 5V input using a buck converter and an LDO
- TVS diode protection at exposed interfaces

---

## Overview

| | |
|---|---|
| **LTE IC** | EG195U |
| **Board** | 4-layer PCB |
| **SIM support** | Dual SIM |
| **Host interface** | SPI / UART through a Picoblade connector |
| **Other interfaces** | USB |
| **Antennas** | Main cellular antenna, Bluetooth/Wi-Fi antenna |
| **Input power** | 5V |
| **Status** | Being integrated into an IoT gateway device |
| **Design tool** | Altium Designer |

---

## System architecture

The EG195U sits at the center of the design and connects to two SIM interfaces, a USB port and two antenna paths. A Picoblade connector links the module to a host controller over SPI/UART and also carries the 5V input.

### Interfaces

| Block | Interface |
|---|---|
| Host controller | SPI / UART through Picoblade connector |
| SIM1, SIM2 | SIM interfaces on the LTE IC |
| USB | USB connector |
| ANT_MAIN | Main cellular antenna |
| ANT_BT/WIFI | Bluetooth/Wi-Fi antenna |

---

## Power design

The module is supplied with 5V through the Picoblade connector. A buck converter steps the input down to a supply rail efficiently, and an LDO generates a low-noise rail where a clean supply is needed.

---

## Protection

- **TVS diodes** at exposed interfaces clamp ESD and transients before they reach the IC's pins.
- **Push-button switches** provide power and reset control.

---

## IoT gateway integration

The module is currently being integrated into an IoT gateway device. In this setup the gateway uses the module's cellular connection for internet access and for uploading data to the cloud.

---

## 3D model

The 3D model of the board is in the `3d-output` folder as a PDF generated from the Altium output job. GitHub cannot display it, so download it and open it in Adobe Acrobat Reader:

1. Open the file in Adobe Acrobat Reader.
2. Left-click on the 3D model area.
3. When Adobe asks, choose to trust the source.
4. Left-click on the model again to activate it, then rotate and zoom as needed.

---

## Tools

- Altium Designer for schematic capture and PCB layout
