# Hardware Architecture & Pinout Map

The Hackbat is a modular, multi-protocol hardware platform. HB-OS is architected to maximize the parallel processing capabilities of the dual-core RP2040 to interface with three primary wireless chipsets and an interface peripheral network.

## 📡 Wireless Sub-Modules

### 1. Sub-1 GHz Radio (Texas Instruments CC1101)
*   **Purpose:** Transmitting and receiving sub-GHz industrial frequencies (default: 433.92 MHz).
*   **Bus Interface:** SPI (Shared with the main system bus).
*   **Critical Pin:** `GPIO 7` acts as the GDO0 digital output data line to capture raw signal pulses.

### 2. Near-Field Communication (NXP PN532)
*   **Purpose:** RFID and NFC tag interrogation, dumping, and hardware target spoofing.
*   **Bus Interface:** I2C (Shared with the visual OLED screen).
*   **Critical Pins:** `GPIO 5` handles hardware interrupts (IRQ), and `GPIO 6` handles hard resetting the chip layout.

### 3. Wi-Fi 2.4GHz Engine (ESP-12F / ESP8266)
*   **Purpose:** Network mapping, wireless deauthing, and captive portal execution.
*   **Bus Interface:** Hardware Serial (UART1).
*   **Data Routing:** `GPIO 8` (RX) and `GPIO 9` (TX) establish a direct inter-chip pipeline allowing the RP2040 menu to command the network processor.

---

## 🎛️ Complete System Register Map


| Component | Signal Line | RP2040 GPIO Pin |
| :--- | :--- | :--- |
| **SH1106 OLED** | I2C SDA / SCL | Default I2C0 Pins |
| **Navigation** | Button UP | GPIO 2 (Pull-Up) |
| **Navigation** | Button DOWN | GPIO 3 (Pull-Up) |
| **Navigation** | Button SELECT | GPIO 4 (Pull-Up) |
| **PN532 NFC** | Interrupt (IRQ) | GPIO 5 |
| **PN532 NFC** | Reset (RST) | GPIO 6 |
| **CC1101 Radio** | Data (GDO0) | GPIO 7 |
| **ESP-12F Wi-Fi**| Serial RX Link | GPIO 8 |
| **ESP-12F Wi-Fi**| Serial TX Link | GPIO 9 |
