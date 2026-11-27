# nRF52840 Robotics Expansion PCB (4-Layer)

![Status](https://img.shields.io/badge/status-work%20in%20progress-yellow)
![CAD](https://img.shields.io/badge/EDA-KiCad-314CB0)
![Layers](https://img.shields.io/badge/PCB-4--Layer-green)

> [!IMPORTANT]
> **Status: Active Engineering Development (Target Freeze: 2027-01-31)**
> Currently in Rev. 1 electrical design review. Manufacturing outputs and bring-up plan will be published upon Rev. 2 completion.

## Overview
Custom 4-layer expansion board built around the Nordic nRF52840 (`aQFN-73`) for robotic actuation and inertial sensing, engineered with DFM/DFA/DFT rules and controlled-impedance RF routing.

## Hardware Specifications
- **MCU:** Nordic nRF52840 (`aQFN-73`) with 50 Ω RF feedline and Π-matching network
- **Power Stage:** AP62150Z6 buck converter, high-side P-MOSFET soft-start, TVS & reverse-polarity protection
- **Peripherals:** ICM-42688-P IMU (SPI), 74LVC1G125/126 tri-state buffers for half-duplex UART servo bus
- **Stackup:** 4-Layer (`Signal/PWR - GND - GND - Signal/PWR`)

## Repository Structure
- `/hardware`: KiCad schematic, PCB layout, and project-local symbol/footprint libraries
- `/docs`: Power calculations, stackup impedance analysis, and `BRINGUP.md`
- `/fabrication`: Gerber X2, drill files, CPL, and BOM with primary + alternate MPNs

## Milestones
- [ ] **Rev. 1 (2027-01-10):** Electrical calculations, ERC = 0, stackup selection, aQFN-73 fanout check, Test Points & fiducials
- [ ] **Rev. 2 (2027-01-31):** 4-layer layout, DRC = 0, 50 Ω RF line, external Gerber verification, `/fabrication` package, and `BRINGUP.md`
