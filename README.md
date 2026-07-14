# RX-8 Custom Infotainment System

A full-stack aftermarket infotainment replacement for a Mazda RX-8, developed as a final-year individual engineering project (BEng Electronic Engineering, Royal Holloway University of London — **First Class**, dissertation graded **81%**).

The system replaces the OEM head unit and integrates directly with the car's existing CAN bus, audio amplifiers, climate control unit, and CD changer — most of which use undocumented, proprietary protocols that had to be reverse engineered from scratch. It spans custom four-layer PCB design, embedded firmware, and a full Qt/QML application, and is built and running in the vehicle.

![Assembled PCB](Documents/Photos/PCB/PopulatedPCB%5BFront%5D.jpeg)

A full build demo is available [here](Documents/Demo.mp4).

## Architecture

Three-processor system, each handling a distinct role:

| Processor | Role |
|---|---|
| **STM32H750VBT6** | CAN bus gateway, real-time vehicle protocol decoding (CCU, CD changer, OEM audio), RTC/backlight/system control |
| **Raspberry Pi 5** | Qt6/QML user interface, Bluetooth (BlueZ/oFono/obexd), audio routing (PipeWire/ALSA), CarPlay integration |
| **ESP32-S3** | Peripheral control — ambient lighting, WS2812B driving, secondary CAN interface for bench testing |

All three communicate over a custom 20-byte framed UART/IPC protocol (start-byte delimited, CRC8-checked) running between the Pi, STM32, and ESP32.

![System architecture](Documents/Hardware_Architecture.jpg)

## What it does

**CAN bus gateway** — FDCAN1/FDCAN2 dual-controller bring-up on the STM32H750, forwarding at ~28 µs measured latency. 18 unique CAN IDs decoded from live RX-8 traffic and mapped to vehicle signals (RPM, speed, steering, warnings).

![CAN bus capture](Documents/Photos/CAN_Gateway/CAN_Trace1.png)

**Reverse-engineered vehicle protocols** — the RX-8 uses several undocumented buses with no public documentation:

- **CCU (climate control unit)**: 4800 baud, 8E1, inverted UART — full packet structure decoded from oscilloscope captures and re-implemented in firmware.

  ![CCU UART reverse engineering](Documents/Photos/CCU_Reverse_Engineering/RX_AND_TX.png)

- **CD changer**: proprietary PWM bus, nibble-based BCD encoding with XOR+1 checksum — decoded and replicated.

  ![CD changer bus capture](Documents/Photos/CD%20Changer/full%20data%20bus.webp)

- **OEM audio output stage**: characterised the differential amplifier output (NJM4556A, virtual-ground biasing) to interface cleanly with the new head unit.

**Custom 4-layer PCB** (KiCad, JLCPCB-manufactured) — integrates the STM32H750, CAN transceivers, TDA7719/TDA7388 audio ICs, Si4703 FM tuner, automotive-grade power protection (reverse polarity, TVS clamping, ACC ignition switching), and connectors for all vehicle interfaces.

| Populated (front) | Populated (back) | Final assembly |
|---|---|---|
| ![PCB front](Documents/Photos/PCB/PopulatedPCB%5BFront%5D.jpeg) | ![PCB back](Documents/Photos/PCB/PopulatedPCB%5BBACK%5D.jpeg) | ![Final assembly](Documents/Photos/PCB/FinalAssembly.jpeg) |

**Qt6/QML application** — StackView-based navigation, live CAN data display, climate control, ambient lighting control, Bluetooth calling/audio/contacts (PBAP), CarPlay via Carlinkit, and CD/media playback pages.

**Automotive-grade hardware engineering** — proper reverse-polarity and TVS protection on all vehicle-facing inputs, differential CAN/USB routing, and debugging of real automotive edge cases (back-feed through body diodes, RTC domain persistence across power cycles, etc.).

## Repository structure

```
├── Application/          # Qt6/QML UI running on the Raspberry Pi 5
├── Embedded Software/    # STM32H750 firmware (CAN gateway, protocol decoders, UART/IPC) + ESP32-S3 firmware
├── PCBs/                 # KiCad schematics and 4-layer PCB layout
├── Documents/            # Dissertation, supporting reports, protocol definitions, and photo evidence
└── README.md
```

## Skills demonstrated

Embedded firmware (C, HAL-style drivers, DMA, interrupt-driven UART), four-layer PCB design and bring-up (KiCad), Qt/QML application development, CAN bus systems (FDCAN, socketcan), reverse engineering of undocumented serial and PWM protocols from oscilloscope/logic analyser captures, automotive electrical design (protection, power architecture), and cross-processor system integration.

## Status

Core CAN gateway, protocol decoding, PCB, and primary UI pages (climate, ambient lighting, Bluetooth, CarPlay, CD) are implemented and tested on hardware. See individual folders for current state of any in-progress subsystems.

## Documentation

- [Final Dissertation](Documents/FinalReport.pdf) — full write-up covering requirements, design rationale, testing, and evaluation (First Class, 81%)
- [Viva Poster](Documents/Viva_Poster.pdf)
- [Protocol Definitions](Documents/Protocol_Definition.xlsx) — decoded CAN, CCU, and CD-changer bus specifications
- [Demo Video](Documents/Demo.mp4)

## Author

Bradley Port — Final-year BEng Electronic Engineering, Royal Holloway University of London.
[LinkedIn](https://www.linkedin.com/in/bradleyport/) · [Portfolio](#)
