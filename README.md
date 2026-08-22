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
* **RF Front-End:** 2.4 GHz **nRF24L01+ PA+LNA** transceiver module with integrated Power Amplifier (PA) and Low-Noise Amplifier (LNA) for long-range sensitivity (up to $-95\text{ dBm}$ @ $250\text{ kbps}$), resolving link range constraints from prior seasons (FSA & FSS 2026).
* **Antenna Interface:** Edge/chassis-mountable **SMA Female (Jack)** connector ($50\,\Omega$) matched for external 2.4 GHz high-gain omnidirectional whip antennas (or IPEX interface).
* **Dedicated 3.3V LDO Regulation:** On-board **LM1117MP-3.3** low-dropout regulator with coupling capacitors ($10\,\mu\text{F}$ input/output) providing clean, high-current 3.3 V to the transceiver independently of the Arduino Nano internal regulator.
* **Status LED Indicators:** Dedicated software-controlled LEDs for radio link communication activity and transceiver hardware detection.
* **Testability:** Dedicated test points including `TP1` (`nrf_power_tp`) and signal test pads.
* **Mechanical Integration:** Four symmetric **M3 mounting holes** (3.2 mm drill diameter) for securing within a custom 3D-printed enclosure using M3 heat-set threaded inserts.

---

## 2. Schematic & Hardware Documentation

The official schematic sheet is available as an exportable PDF in the repository root:
📄 **[Schematics-1.0.pdf](Schematics-1.0.pdf)**

The formal project requirements and test procedures are defined in:
📄 **[WO_TE-IFS09-TeleReceiver.pdf](WO_TE-IFS09-TeleReceiver.pdf)**

### 2.1 Schematic Subsystem Summary

1. **Power Regulation (LM1117MP-3.3):**
   * Drops 5V bus power from the USB-C / Arduino rail to a dedicated 3.3V plane.
   * Filtered by $10\,\mu\text{F}$ input capacitor ($C_5$) and $10\,\mu\text{F}$ output capacitor ($C_4$).
2. **nRF24L01+ Breakout & Decoupling:**
   * Transceiver decoupling network: $1\,\mu\text{F}$ ($C_1$) and $10\,\text{nF}$ ($C_2$) close to $V_{CC}$ and $GND$.
   * Dedicated power test point: `TP1` (`nrf_power_tp`).
3. **Status Indicators:**
   * **Comm Status Indicator (D1 LED + $2\,\text{k}\Omega$ R1):** Connected to Arduino **`D2`**. Blinks on active packet transmission or remains solid on link establishment.
   * **nRF24 Detected Indicator (D2 LED + $2\,\text{k}\Omega$ R2):** Connected to Arduino **`D3`**. Illuminates when `radio.isChipConnected()` succeeds, isolating hardware socket issues.

---

## 3. Pinout & Hardware Interfacing

> [!IMPORTANT]
> **Authoritative Pinout Notice:**  
> The pinout illustrated below is the **definitive, verified hardware pinout** implemented in [`Schematics-1.0.pdf`](Schematics-1.0.pdf) and firmware integration (matching the standard RF-NANO pin mapping). It supersedes the preliminary draft pinout in the initial Work Order text.
> 
> * **`CE` (Chip Enable)** is mapped to **`D7`** (ATmega328P `PD7` / Pin 11).
> * **`CSN` (Chip Select Not)** is mapped to **`D8`** (ATmega328P `PB0` / Pin 12).
> * **`Comm_status_indicator`** is mapped to **`D2`** (`PD2`).
> * **`nRF24_detected`** is mapped to **`D3`** (`PD3`).
> * Hardware SPI lines: `MOSI` $\rightarrow$ **`D11`**, `MISO` $\rightarrow$ **`D12`**, `SCK` $\rightarrow$ **`D13`**.

<p align="center">
  <img src="docs/images/rf_nano_pinout.png" alt="RF-NANO Pinout Diagram" width="850"/>
</p>

### 3.1 Pinout & Interface Specification Table

| Signal Name | Arduino / ATmega328P Pin | nRF24L01+ Pin | Functional Description |
| :--- | :--- | :--- | :--- |
| **VCC_5V** | `5V` / `VIN` | — | 5.0 V Main Power Bus derived from USB-C (or External VIN) |
| **VCC_3V3** | `3V3` (LM1117 Out) | `VCC` (Pin 2) | Regulated & Decoupled 3.3 V Power Supply |
| **GND** | `GND` | `GND` (Pin 1) | Common System Ground Reference |
| **Comm_status_indicator** | **`D2`** (`PD2` / Pin 5) | — | Radio Link Status LED (D1 with $2\,\text{k}\Omega$) |
| **nRF24_detected** | **`D3`** (`PD3` / Pin 6) | — | nRF24 Detection Status LED (D2 with $2\,\text{k}\Omega$) |
| **CE** | **`D7`** (`PD7` / Pin 11) | `CE` (Pin 3) | Transceiver Chip Enable (RX/TX mode control) |
| **CSN** | **`D8`** (`PB0` / Pin 12) | `CSN` (Pin 4) | SPI Chip Select Not (Active Low) |
| **MOSI** | **`D11`** (`PB3` / Pin 15) | `MOSI` (Pin 6) | SPI Master Out Slave In |
| **MISO** | **`D12`** (`PB4` / Pin 16) | `MISO` (Pin 7) | SPI Master In Slave Out |
| **SCK** | **`D13`** (`PB5` / Pin 17) | `SCK` (Pin 5) | SPI Serial Clock |
| **TX / RX** | `TX0` (`PD1`) / `RX0` (`PD0`)| — | USB-UART Serial Communication to PC (115200 Baud) |

### 3.2 Firmware Initialization Example

When initializing the radio and status LEDs in firmware (`SW/`):

```cpp
#include <SPI.h>
#include <RF24.h>

// Definitive Pinout from Schematics-1.0
#define LED_COMM_STATUS  2
#define LED_NRF_DETECTED 3
#define CE_PIN           7
#define CSN_PIN          8

RF24 radio(CE_PIN, CSN_PIN);

void setup() {
    Serial.begin(115200);
    pinMode(LED_COMM_STATUS, OUTPUT);
    pinMode(LED_NRF_DETECTED, OUTPUT);
    digitalWrite(LED_COMM_STATUS, LOW);
    digitalWrite(LED_NRF_DETECTED, LOW);

    if (radio.begin() && radio.isChipConnected()) {
        digitalWrite(LED_NRF_DETECTED, HIGH); // Turn ON LED when nRF24 is detected
        Serial.println(F("nRF24L01+ initialized and detected successfully."));
    } else {
        digitalWrite(LED_NRF_DETECTED, LOW);
        Serial.println(F("Error: nRF24L01+ hardware not responding!"));
        while (1);
    }
    
    // Configure radio parameters (channel, payload size, data rate)...
}
```

---

## 4. Mechanical & Enclosure Constraints

* **Mounting:** 4x M3 mounting holes placed symmetrically for M3 screws / brass heat-set inserts.
* **Enclosure Clearance:** Designed for a 3D-printed enclosure (PLA/PETG) with direct access cutouts for:
  1. USB-C cable mating.
  2. SMA / IPEX antenna connector pass-through.
  3. Status LED visibility (`Comm_status_indicator` and `nRF24_detected`).

---

## 5. Repository Structure

```
IFS09-TE-TeleReceiver/
├── docs/                              # Documentation Assets
│   └── images/
│       └── rf_nano_pinout.png         # Definitive Pinout Diagram
├── IFS09-TeleReceiver/                # Hardware Design Files (KiCad 8.x)
│   ├── IFS09-TeleReceiver.kicad_pro   # KiCad Project File
│   ├── IFS09-TeleReceiver.kicad_sch   # Schematic Sheet
│   ├── IFS09-TeleReceiver.kicad_pcb   # PCB Layout File
│   └── IFS09-TeleReceiver.kicad_prl   # KiCad Project Local Settings
├── SW/                                # Firmware & Test Sketches
│   └── (Arduino / PlatformIO receiver firmware sketches)
├── Schematics-1.0.pdf                 # Exported Schematic Diagram (v1.0)
├── WO_TE-IFS09-TeleReceiver.pdf       # Official Work Order Document (Rev 1)
├── .gitignore                         # Git ignore file
└── README.md                          # Project Documentation
```

---

## 6. Verification & Testing Protocol

Before deploying the board trackside, each manufactured unit must pass the four-stage verification protocol outlined in the Work Order:

```mermaid
flowchart LR
    A[1. Power Rail Verification] --> B[2. SPI & Module Init]
    B --> C[3. USB-Serial Stream Test]
    C --> D[4. Vehicle Dynamic Range Test]
```

1. **Power Supply Rails Verification:**
   * Check continuity and verify resistance across `TP_5V`-`GND` and `TP1` (`3V3`)-`GND` ($> 10\,\text{k}\Omega$).
   * Connect USB-C power: Verify $5.00\,\text{V} \pm 0.25\,\text{V}$ and $3.30\,\text{V} \pm 0.10\,\text{V}$ at `TP1`.
2. **Microcontroller to Transceiver Interface Test:**
   * Flash test firmware with the `RF24` library (`RF24 radio(7, 8);`).
   * Verify `radio.begin() == true` and `radio.isChipConnected() == true` (verify `nRF24_detected` LED lights up on `D3`).
   * Check SPI clock waveforms on `SCK` via oscilloscope/logic analyzer.
3. **USB-Serial Communication Test (PuTTY):**
   * Connect board to PC via USB-C at **115200 baud** (8-N-1, No Flow Control).
   * Stream data continuously for 10 minutes; ensure 0% framing errors or data packet corruption.
4. **Vehicle Dynamic Range & Track Test:**
   * Place receiver in the pit lane with external 2.4 GHz antenna.
   * Verify Packet Reception Rate ($\text{PRR} \ge 95\%$) at line-of-sight distances $\ge 300\,\text{m}$ under race-condition electrical noise.

---

## 7. Post-Design Requirement: Design Report

Upon completing PCB manufacturing, assembly, and testing, a formal **Design Report** must be submitted including:
* Detailed schematic and PCB layout documentation.
* Complete Bill of Materials (BOM) with manufacturer part numbers.
* 3D mechanical enclosure integration and clearance validation.
* Measured test results (voltage rails, oscilloscope captures, serial logs, and RF range measurements).
* Design iterations, assembly notes, and recommendations for future vehicle revisions.

---

## 8. Author & Team Info

* **Subsystem:** Telemetry Subsystem (TE)
* **Author:** Andrés Sánchez de Ágreda
* **Team:** [ISC Formula Student Racing Team](https://www.comillas.edu/) — Universidad Pontificia Comillas (ICAI)
* **Season:** 2026 / 2027