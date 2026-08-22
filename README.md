# IFS09 Telemetry Receiver (IFS09-TE-TeleReceiver)

[![Formula Student](https://img.shields.io/badge/Formula%20Student-ISC-yellow.svg)](https://www.comillas.edu/)
[![Season](https://img.shields.io/badge/Season-2026%2F2027-blue.svg)]()
[![Hardware](https://img.shields.io/badge/EDA-KiCad%208.x-orange.svg)]()
[![Microcontroller](https://img.shields.io/badge/MCU-ATmega328P%20(Nano%20USB--C)-green.svg)]()
[![Transceiver](https://img.shields.io/badge/RF-nRF24L01%2B%20PA%2BLNA%20(2.4GHz)-red.svg)]()

Official hardware design, schematic, PCB layout, and firmware repository for the **IFS09 Telemetry Receiver Board** of the **ISC Formula Student Racing Team** (Season 2026/2027).

---

## 1. Project Overview

The **IFS09 Telemetry Receiver** functions as the primary ground station receiving unit for the IFS09 race car. It captures real-time wireless telemetry packets (CAN-bus diagnostics, powertrain parameters, battery management data, and vehicle dynamics) broadcast from the car over 2.4 GHz RF, and forwards the uncorrupted data stream over USB-Serial to the trackside engineering computer.

### Key Highlights
* **Processing & USB Interface:** Arduino Nano 3.0 with native **USB-C** connector powered by the ATmega328P (16 MHz, 5V logic).
* **RF Front-End:** 2.4 GHz **nRF24L01+ PA+LNA** transceiver module with integrated Power Amplifier and Low-Noise Amplifier for long-range sensitivity (up to $-95\text{ dBm}$ @ $250\text{ kbps}$).
* **Antenna Interface:** Edge/chassis-mountable **SMA Female (Jack)** connector ($50\,\Omega$) matched for external 2.4 GHz high-gain omnidirectional whip antennas (or IPEX interface).
* **Power & Signal Integrity:** Decoupled 3.3V regulation, low-ESR capacitors for RF burst current smoothing, and dedicated power/status LED indicators.
* **Testability:** Dedicated surface-mount testpoints on power rails and SPI/UART signal lines.
* **Mechanical Integration:** Four symmetric **M3 mounting holes** (3.2 mm drill diameter) for securing within a custom 3D-printed enclosure using M3 heat-set threaded inserts.

---

## 2. Pinout & Hardware Interfacing

> [!IMPORTANT]
> **Authoritative Pinout Notice:**  
> The pinout illustrated below is the **definitive, verified hardware pinout** for the receiver module and firmware integration. It supersedes the preliminary draft pinout listed in the initial Work Order document (`WO_TE-IFS09-TeleReceiver.pdf`).
> 
> * **`CE` (Chip Enable)** is mapped to **`D7`** (ATmega328P `PD7` / Pin 11).
> * **`CSN` (Chip Select Not)** is mapped to **`D8`** (ATmega328P `PB0` / Pin 12).
> * Hardware SPI lines: `MOSI` $\rightarrow$ **`D11`**, `MISO` $\rightarrow$ **`D12`**, `SCK` $\rightarrow$ **`D13`**.

<p align="center">
  <img src="docs/images/rf_nano_pinout.png" alt="RF-NANO Pinout Diagram" width="850"/>
</p>

### 2.1 Pinout & Interface Specification Table

| Signal Name | Arduino / ATmega328P Pin | nRF24L01+ Pin | Functional Description |
| :--- | :--- | :--- | :--- |
| **VCC_5V** | `5V` / `VIN` | — | 5.0 V Main Power Bus derived from USB-C (or External VIN) |
| **VCC_3V3** | `3V3` | `VCC` | Regulated & Decoupled 3.3 V Power Supply |
| **GND** | `GND` | `GND` | Common System Ground Reference |
| **CE** | **`D7`** (`PD7` / Pin 11) | `CE` | Transceiver Chip Enable (RX/TX mode control) |
| **CSN** | **`D8`** (`PB0` / Pin 12) | `CSN` | SPI Chip Select Not (Active Low) |
| **MOSI** | **`D11`** (`PB3` / Pin 15) | `MOSI` | SPI Master Out Slave In |
| **MISO** | **`D12`** (`PB4` / Pin 16) | `MISO` | SPI Master In Slave Out |
| **SCK** | **`D13`** (`PB5` / Pin 17) | `SCK` | SPI Serial Clock |
| **TX / RX** | `TX0` (`PD1`) / `RX0` (`PD0`)| — | USB-UART Serial Communication to PC (115200 Baud) |

### 2.2 Firmware Initialization Example

When initializing the radio using the `RF24` library in firmware (`SW/`), use pins `7` and `8`:

```cpp
#include <SPI.h>
#include <RF24.h>

// Definitive Pinout: CE = D7, CSN = D8
#define CE_PIN  7
#define CSN_PIN 8

RF24 radio(CE_PIN, CSN_PIN);

void setup() {
    Serial.begin(115200);
    if (!radio.begin()) {
        Serial.println(F("Error: nRF24L01+ hardware not responding!"));
        while (1);
    }
    // Radio configuration...
}
```

---

## 3. Hardware & Mechanical Requirements

### 3.1 On-Board Indicators & Testpoints
* **Status LEDs:**
  * Power supply status LED (3.3V and 5V rail health).
  * Data transmission (TX) and reception (RX) activity LEDs.
* **Test Points (Labeled on Silkscreen):**
  * `TP_5V`, `TP_3V3`, `TP_GND` for DC rail and ripple verification.
  * `TP_SCK`, `TP_MOSI`, `TP_MISO`, `TP_CE`, `TP_CSN` for SPI signal integrity checks.
  * `TP_UART_TX`, `TP_UART_RX` for serial line debugging.

### 3.2 Mechanical Enclosure
* **Mounting:** 4x M3 mounting holes placed symmetrically for M3 screws / brass heat-set inserts.
* **Enclosure Clearance:** Designed for a 3D-printed enclosure (PLA/PETG) with direct access cutouts for:
  1. USB-C cable mating.
  2. SMA / IPEX antenna connector pass-through.
  3. LED light pipes / visual indicators.

---

## 4. Repository Structure

```
IFS09-TE-TeleReceiver/
├── docs/                              # Documentation Assets
│   └── images/
│       └── rf_nano_pinout.png         # Definitive RF-NANO Pinout Diagram
├── IFS09-TeleReceiver/                # Hardware Design Files (KiCad)
│   ├── IFS09-TeleReceiver.kicad_pro   # KiCad Project File
│   ├── IFS09-TeleReceiver.kicad_sch   # Schematic Sheet
│   ├── IFS09-TeleReceiver.kicad_pcb   # PCB Layout File
│   └── IFS09-TeleReceiver.kicad_prl   # KiCad Project Local Settings
├── SW/                                # Firmware & Test Sketches
│   └── (Arduino / PlatformIO receiver firmware sketches)
├── WO_TE-IFS09-TeleReceiver.pdf       # Official Work Order Document (Rev 1)
├── .gitignore                         # Git ignore file
└── README.md                          # Project Documentation
```

---

## 5. Verification & Testing Protocol

Before deploying the board trackside, each manufactured unit must pass the four-stage verification protocol outlined in the Work Order:

```mermaid
flowchart LR
    A[1. Power Rail Verification] --> B[2. SPI & Module Init]
    B --> C[3. USB-Serial Stream Test]
    C --> D[4. Vehicle Dynamic Range Test]
```

1. **Power Supply Rails Verification:**
   * Measure unpowered resistance across `TP_5V`-`GND` and `TP_3V3`-`GND` ($> 10\,\text{k}\Omega$).
   * Connect USB-C power: Verify $5.00\,\text{V} \pm 0.25\,\text{V}$ and $3.30\,\text{V} \pm 0.10\,\text{V}$.
   * Verify power LED illumination.
2. **Microcontroller to Transceiver Interface Test:**
   * Flash test firmware with the `RF24` library (`RF24 radio(7, 8);`).
   * Verify `radio.begin() == true` and `radio.isChipConnected() == true`.
   * Check SPI clock waveforms on `TP_SCK` via oscilloscope/logic analyzer.
3. **USB-Serial Communication Test (PuTTY):**
   * Connect board to PC via USB-C at **115200 baud** (8-N-1, No Flow Control).
   * Stream data continuously for 10 minutes; ensure 0% framing errors or data packet corruption.
4. **Vehicle Dynamic Range & Track Test:**
   * Place receiver in the pit lane with external 2.4 GHz antenna.
   * Verify Packet Reception Rate ($\text{PRR} \ge 95\%$) at line-of-sight distances $\ge 300\,\text{m}$ under race-condition electrical noise.

---

## 6. Post-Design Requirement: Design Report

Upon completing PCB manufacturing, assembly, and testing, a formal **Design Report** must be submitted including:
* Detailed schematic and PCB layout documentation.
* Complete Bill of Materials (BOM) with manufacturer part numbers.
* 3D mechanical enclosure integration and clearance validation.
* Measured test results (voltage rails, oscilloscope captures, serial logs, and RF range measurements).
* Design iterations, assembly notes, and recommendations for future vehicle revisions.

---

## 7. Author & Team Info

* **Subsystem:** Telemetry Subsystem (TE)
* **Author:** Andrés Sánchez de Ágreda
* **Team:** [ISC Formula Student Racing Team](https://www.comillas.edu/) — Universidad Pontificia Comillas (ICAI)
* **Season:** 2026 / 2027