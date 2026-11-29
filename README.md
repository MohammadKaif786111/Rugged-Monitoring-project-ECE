# Rugged Monitoring – 4-Channel Data Acquisition Board

## Project Overview

This project focuses on the schematic design of a 4-channel industrial data acquisition board as part of the **Rugged Monitoring Electronics R&D take-home assignment**.

The system is designed to interface with:

- **2 × PT100 RTD channels** for temperature measurement.
- **2 × 4–20 mA channels** for industrial transmitter signal acquisition.

The design is developed using KiCad, with an emphasis on measurement accuracy, input protection, reliable power management and microcontroller interfacing.

## System Architecture

The major functional blocks include:

1. 24V DC input power supply.
2. Input protection against reverse wiring and voltage surges.
3. Regulated power supply for electronic circuits.
4. PT100 sensor interface (2 channels).
5. 4–20 mA current input interface (2 channels).
6. Microcontroller and measurement interface.

## Design Approach

The design focuses on the following aspects:

- PT100 signal acquisition and temperature measurement.
- 4–20 mA current-to-voltage signal conditioning.
- Selection of measurement components based on accuracy requirements.
- Power supply regulation from a 24V DC input.
- Protection against electrical surges, reverse wiring and noise.
- PT100 measurement error budget and accuracy estimation.
- Component selection based on datasheets and design calculations.

## Tools Used

- **KiCad:** Schematic design.
- **Component Datasheets:** Component selection and verification.
- **GitHub:** Project documentation and version control.

## Repository Structure

| Folder | Contents |
|---|---|
| `01_KiCad_Project/` | Complete KiCad schematic project and channel sheets |
| `02_PDF_Report/` | Final project report, block diagram, calculations and PT100 error budget |
| `03_BOM/` | Bill of Materials with component details |
| `README.md` | Project overview and documentation |

## Project Status

- Schematic Design: Completed
- Electrical Rules Check (ERC): Completed
- Bill of Materials: Prepared
- PDF Documentation: Prepared
- PCB Layout: Not included
- Hardware Fabrication and Testing: Not performed

## AI Usage Note

AI tools were used as an assistance during technical research, understanding component selection and documentation.

The design decisions, component choices and calculations were reviewed against relevant datasheets and engineering requirements. The AI usage note in the project report explains how AI assistance was used and where independent engineering judgment was applied.

## Author

**Mohd Kaif Idrisi**  
B.Tech – Electronics and Communication Engineering  
Govind Ballabh Pant University of Agriculture and Technology (GBPUAT)

## Note

This submission represents a schematic-level hardware design and engineering documentation. It is not a fabricated or hardware-validated product.
