# Rugged Monitoring – Temperature Monitoring System

## Project Overview

This project focuses on the schematic design of an industrial temperature monitoring system developed using KiCad as part of the Rugged Monitoring firmware engineering take-home assignment.

The design incorporates two types of measurement channels:

- **PT100 RTD Interface:** For resistance-based temperature sensing.
- **4–20 mA Current Loop Interface:** For industrial current-loop signal measurement.

The objective is to develop a reliable measurement interface with appropriate signal conditioning, power management and circuit protection.

## System Architecture

The system consists of the following sections:

1. 24V DC Input Power Supply
2. Input Protection and Surge Protection
3. 3.3V Power Regulation
4. PT100 Sensor Interface
5. 4–20 mA Current Input Interface
6. Microcontroller Interface
7. Signal Acquisition and Processing

## Design Tools

- KiCad – Schematic Design
- Electronic Component Datasheets – Component Selection and Verification

## Repository Contents

| File | Description |
|---|---|
| RM_GBPUAT.kicad_sch | Main schematic |
| RM_GBPUAT.kicad_pro | KiCad project configuration |
| pt100_1.kicad_sch | PT100 channel sheet |
| pt100_2.kicad_sch | PT100 channel sheet |
| current_1.kicad_sch | Current input channel |
| current_2.kicad_sch | Current input channel |
| RM_GBPUAT BOM.csv | Bill of Materials |

## Design Considerations

- Input voltage protection
- Surge and transient protection
- Power supply regulation
- Sensor signal conditioning
- Measurement accuracy
- Component selection based on datasheets
- Interface compatibility with the microcontroller

## Project Status

- Schematic design: Completed
- Electrical Rules Check (ERC): Completed
- Bill of Materials: Prepared
- PCB Layout: Not included
- Hardware Fabrication and Testing: Not performed

## Author

Electronics and Communication Engineering

## Note

This repository contains the schematic-level design and associated documentation. It does not represent a fabricated or hardware-validated product.
