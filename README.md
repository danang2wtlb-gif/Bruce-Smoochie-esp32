# ESP32 Bruce Wireless Pentest Deck

Standalone ESP32-S3 based wireless pentesting and embedded security research platform built on Bruce firmware.  
Designed for hands-on wireless security analysis, wardriving, RF replay research, and physical red team simulations.

---

## Overview

The ESP32 Bruce Wireless Pentest Deck is a portable, battery-powered multi-radio security research platform integrating Wi-Fi, Bluetooth, Sub-GHz RF, 2.4 GHz IoT communication, infrared, NFC, and GPS capabilities into a single standalone device.

The platform extends Bruce firmware with custom C++ modifications to enable direct on-device interaction with wireless protocols without requiring a tethered laptop.

This project focuses on visibility, research, and authorized security testing in controlled environments.

---

## Core Features

### Wi-Fi Analysis
- Real-time network scanning
- Encryption identification (WEP, WPA, WPA2)
- Signal strength monitoring
- Wireless reconnaissance for authorized assessments

### Bluetooth / BLE Discovery
- Device enumeration
- Advertising packet observation
- Basic protocol interaction and visibility analysis

### Sub-GHz RF (CC1101)
- Support for 315 / 433 / 868 / 915 MHz bands
- Capture and replay of unencrypted RF signals
- Demonstration of replay vulnerabilities in IoT systems
- Spectrum observation for RF activity analysis

### 2.4 GHz IoT (nRF24L01)
- Packet capture and replay for low-power IoT devices
- Demonstration of unsecured communication channels
- Basic 2.4 GHz congestion visualization

### Infrared (IR RX/TX)
- Capture IR remote signals
- Replay commands for research and demonstration
- Educational visualization of unauthenticated IR protocols

### NFC / RFID (PN532)
- Tag UID extraction
- ISO/IEC 14443 compatible tag identification
- RFID cloning research in controlled environments

### GPS Wardriving
- Location logging during wireless surveys
- Signal-to-location mapping
- Data logging to LittleFS for structured analysis
- Export support for mapping platforms

---

## Hardware Architecture

### Microcontroller
- ESP32-S3
  - Integrated Wi-Fi
  - Integrated Bluetooth / BLE
  - Dual-core architecture
  - Optimized for embedded security applications

### External Modules
- CC1101 RF Transceiver (Sub-GHz)
- nRF24L01 (2.4 GHz IoT)
- PN532 (NFC / RFID)
- Infrared Transceiver (RX/TX)
- GPS Module

### Storage
- LittleFS for signal and log persistence

### Power
- Battery powered
- Optimized firmware for 3+ hours of field operation

---

## Firmware

Built on top of Bruce firmware with custom C++ extensions enabling:

- Standalone RF replay
- IR signal replay
- RFID cloning support
- GPS logging integration
- Power optimization tuning

The firmware is designed for standalone embedded security research without reliance on external computing devices.

---

## Typical Workflow

1. Power on device
2. Select protocol mode (Wi-Fi, BLE, Sub-GHz, IR, NFC, etc.)
3. Observe real-time wireless activity
4. Capture and log relevant signals
5. Analyze findings for defensive improvements

---

## Ethical Use & Legal Notice

This project is strictly intended for:

- Educational purposes
- Authorized penetration testing
- Security research in controlled environments

All wireless testing must be conducted with explicit permission.  
Unauthorized interception or replay of signals may violate local laws.

The author assumes no responsibility for misuse.

---

## Repository Structure
