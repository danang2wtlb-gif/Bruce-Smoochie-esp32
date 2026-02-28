# Bruce Smoochie: Standalone Wireless Pentest Deck
> A portable, battery-powered multi-radio wireless security research and education platform built on ESP32-S3 and Bruce firmware.

---

## What Is It?

The Smoochie Board is a compact handheld device that consolidates Wi-Fi, Bluetooth/BLE, Sub-GHz RF, 2.4 GHz IoT, Infrared, NFC/RFID, and GPS into a single standalone unit. It runs a customized version of Bruce firmware and operates entirely off battery — no laptop required.

Built as a capstone research project at Pace University, it is designed for authorized wireless security testing, penetration testing education, red team lab simulations, and hands-on IoT security research.

---

## Hardware

### Core

| Component | Details |
|---|---|
| Microcontroller | ESP32-S3 (dual-core, integrated Wi-Fi + BLE) |
| Display | 1.47" IPS TFT (172×320 RGB) |
| Storage | LittleFS on internal flash (no SD card required) |
| Battery | 800mAh Li-ion with TP4056 charging circuit |
| Runtime | ~2–3 hours of active scanning on a full charge |

### Wireless Modules

| Module | Protocol | Frequency |
|---|---|---|
| Built-in (ESP32-S3) | Wi-Fi 802.11 b/g/n | 2.4 GHz |
| Built-in (ESP32-S3) | Bluetooth / BLE | 2.4 GHz |
| CC1101 | Sub-GHz RF | 315 / 433 / 868 / 915 MHz |
| nRF24L01+PA/LNA | Proprietary IoT RF | 2.4 GHz |
| IR Transceiver | Infrared (NEC, RC5, etc.) | — |
| PN532 | NFC / RFID | 13.56 MHz |
| NEO-6M | GPS (NMEA) | — |

---

## System Architecture

The Smoochie Board integrates multiple wireless transceivers coordinated by the ESP32-S3 using SPI, I2C, and UART buses. The firmware implements a modular abstraction layer to allow protocol switching without requiring a reboot.

- **SPI Bus:** CC1101, nRF24L01, TFT Display
- **I2C Bus:** PN532 (NFC/RFID)
- **UART:** GPS module
- **Internal RF:** Wi-Fi and BLE via ESP32-S3 radio

All modules operate under controlled power management to maintain stable battery performance during multi-protocol scanning.

---

## Capabilities

### Wi-Fi
- Real-time network scanning
- Encryption type identification (WEP, WPA, WPA2)
- Signal strength monitoring and SSID enumeration

### Bluetooth / BLE
- Nearby device discovery
- Advertising packet observation
- Basic protocol visibility and device fingerprinting

### Sub-GHz RF (CC1101)
- Signal capture and replay on 315 / 433 / 868 / 915 MHz
- Demonstration of replay vulnerabilities in remotes, doorbells, and IoT sensors
- Live spectrum activity visualization

### 2.4 GHz IoT (nRF24L01)
- Packet capture and replay for low-power IoT devices
- Demonstration of unsecured communication channels
- 2.4 GHz band activity monitoring

### Infrared
- Capture IR signals from consumer remotes and devices
- Replay commands to demonstrate unauthenticated IR control
- Supports common protocols including NEC and RC5

### NFC / RFID (PN532)
- Tag UID extraction and display
- ISO/IEC 14443-4 compatible tag identification
- MIFARE Classic 1K card detection
- RFID security research in controlled environments

### GPS Logging
- Location tagging of wireless observations (NMEA data)
- Wardriving support with signal-to-location correlation
- Export-ready logs for mapping platforms
- Stable GPS fix in 20–40 seconds outdoors with ceramic patch antenna

---

## Firmware

The Smoochie Board runs Bruce firmware with custom C++ extensions for:

- Multi-radio coordination via SPI, I2C, and UART
- On-device signal capture and replay workflows
- LittleFS-based persistent logging (replaces SD card)
- GPS-tagged event logging
- Unified menu navigation via physical buttons and TFT display
- Power-optimized operation for 2–3 hours of field use

---

## Tested Results

| Test | Result |
|---|---|
| RFID UID read (MIFARE Classic 1K) | ✅ Successful — UID displayed on screen within 4cm range |
| GPS satellite lock (outdoors) | ✅ Stable fix in 20–40 seconds |
| Battery runtime (active scanning) | ✅ ~2–3 hours on 800mAh cell |
| nRF24L01 signal capture | ✅ Validated |
| CC1101 Sub-GHz detection | ✅ Confirmed on initialization |
| IR send/receive | ✅ Successful capture and replay |
| Wi-Fi scanning + Display (on battery) | ✅ Stable, no tethering required |

---

## Repository Structure

```
smoochie-board/
|
├── firmware/          # Bruce firmware extensions and custom modules
├── hardware/          # Schematics, wiring diagrams, PCB files
├── docs/              # Documentation and architecture diagrams
├── images/            # Device photos and UI screenshots
├── LICENSE
└── README.md
```

---

## Usage Workflow

1. Power on — device boots into Bruce firmware menu via battery
2. Select a protocol mode (Wi-Fi, BLE, Sub-GHz, IR, NFC, GPS)
3. Observe live wireless activity on the TFT display
4. Capture or log signals as needed
5. Analyze findings to identify weaknesses and improve defenses

---

## Use Cases

- Wireless security education and classroom labs
- Authorized penetration testing and red team simulations
- IoT protocol vulnerability research
- Pre-deployment wireless infrastructure assessment
- Wardriving and RF signal mapping exercises
- Hands-on training for cybersecurity students and practitioners

---

## Ethical Use & Legal Notice

This device is intended strictly for:

- Authorized security testing with explicit written permission
- Educational and research purposes in controlled environments
- Legal penetration testing engagements

**All wireless testing must be conducted with explicit permission from the network or device owner. Unauthorized interception or replay of signals may violate local, state, and federal laws including the Computer Fraud and Abuse Act (CFAA) and similar statutes.**

The authors assume no responsibility for misuse of this hardware or firmware.

---

## Authors

**CYB691 Capstone, Pace University**

- Arpit Dhameliya

---

## License

MIT License
