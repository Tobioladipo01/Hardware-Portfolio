# Custom Quadcopter Flight Controller

A custom 6-layer flight controller PCB based on the STM32F405 microcontroller for quadcopter flight stabilization and control. It combines an onboard IMU and barometer, a dedicated OSD IC, USB Type-C connectivity for Betaflight, and exposed solder pads for external peripherals.

---

## Key features

- Custom 6-layer PCB built around the **STM32F405** microcontroller
- Hardware architecture designed to support a **4 kHz PID control loop**
- **Bidirectional DShot300** communication for ESC commands and telemetry
- Onboard **IMU** and **barometric pressure sensor** for motion sensing and altitude measurement
- **USB Type-C** connectivity for firmware configuration and communication with Betaflight
- Dedicated **OSD IC** for flight telemetry overlay
- Modular hardware interfaces using **exposed solder pads** for ESCs, GPS modules, radio receivers, cameras, video transmitters, buzzers and LED strips

---

## Overview

| | |
|---|---|
| **Microcontroller** | STM32F405 |
| **Board** | 6-layer PCB |
| **Control loop** | 4 kHz PID |
| **ESC protocol** | Bidirectional DShot300 |
| **Onboard sensors** | IMU (I2C), barometer (SPI) |
| **On-screen display** | Dedicated OSD IC |
| **Configuration** | USB Type-C, Betaflight |
| **Power** | Battery voltage to buck converter (5V system rail) to 3.3V LDOs |
| **Design tool** | Altium Designer |

---

## System architecture

The STM32F405 sits at the center of the design. It reads the IMU and barometer, runs the control loop, and generates motor signals for the ESC board through four timer channels using Bidirectional DShot300. It communicates with the GPS, radio receiver and flight computer over UART, and configures the OSD IC over SPI. The OSD overlays flight telemetry onto the camera feed before it goes to the video transmitter.

### Interfaces

| Peripheral | Interface | Connection |
|---|---|---|
| IMU | I2C | Onboard |
| Barometer | SPI | Onboard |
| OSD IC | SPI | Onboard |
| Runcam Nano 2 camera | Video into OSD | Solder pads |
| Video transmitter [model] | Video out from OSD | Solder pads |
| NEO-7M GPS module | UART | Solder pads |
| Happymodel ES900TX receiver | UART | Solder pads |
| ESC board | 4 timer channels (Bidirectional DShot300) | Solder pads |
| Flight computer | UART | Solder pads |
| LED strip | GPIO | Solder pads |
| Buzzer | GPIO | Solder pads |
| Computer (Betaflight) | USB Type-C | Connector |

### Modular peripheral design

Peripherals connect through exposed solder pads rather than fixed connectors. This keeps the board compact and lets the builder wire in only the modules a given build needs, such as a different GPS, receiver or video transmitter.

---

## Power design

The board is powered from battery voltage (VBAT). A buck converter steps this down to a 5V system rail for efficiency, and two 3.3V LDOs generate [analog / digital] supplies for the microcontroller and sensitive sensors, where low noise matters more than efficiency.

---

## Protection

- **TVS diodes** protect the board against ESD and transients.
- **Decoupling capacitors** stabilize the supply rails for the microcontroller and sensors.

---

## 3D model

The 3D model of the board is in the 3d-output folder as a PDF generated from the Altium output job. GitHub cannot display it, so download it and open it in Adobe Acrobat Reader:

1. Open the file in Adobe Acrobat Reader.
2. Left-click on the 3D model area.
3. When Adobe asks, choose to trust the source.
4. Left-click on the model again to activate it, then rotate and zoom as needed.

---

## Tools

- Altium Designer for schematic capture and PCB layout
