# Flashing Framework & Offensive Module Operations

This guide provides the complete blueprint for programming your raw Hackbat hardware and explains the technical execution steps behind each built-in offensive module.

---

## 💾 1. First-Time Flashing Guide

When your Hackbat arrives from the factory (such as PCBWay), the onboard Raspberry Pi RP2040 chip is completely blank. Follow these precise steps to flash **HB-OS** onto the hardware:

### Prerequisites & Environmental Setup
1. Download and open the **Arduino IDE** on your computer.
2. Navigate to `File -> Preferences`. In the **Additional Boards Manager URLs** field, paste this URL:
   `https://github.com`
3. Open `Tools -> Board -> Boards Manager`, search for `pico`, and install the **Raspberry Pi Pico/RP2040** core engine.
4. Install these required libraries via the IDE Library Manager (`Ctrl + Shift + I`):
   * `Adafruit SH110X`
   * `Adafruit PN532`
   * `SmartRC-CC1101-Driver-Lib`

### The Physical Flashing Sequence
1. Disconnect all power sources (batteries/cables) from the Hackbat.
2. Locate the physical **BOOT** button on your Hackbat circuit board. Press and **hold it down**.
3. While holding the BOOT button, plug a high-quality USB data cable from your PC into the Hackbat.
4. Release the BOOT button. Your computer will open a temporary mass-storage folder named **`RPI-RP2`**.
5. In your Arduino IDE, open your downloaded `Hackbat_OS.ino` sketch.
6. Set your board target: `Tools -> Board -> Raspberry Pi Pico/RP2040 -> Generic RP2040`.
7. Click the **Upload Arrow** in the top left corner. The IDE will compile your code into a `.uf2` file and push it onto the drive. The folder will close automatically, and your Hackbat display will boot into the menu!

---

## ⚡ 2. Offensive Attack Vectors Explained

Once flashed, HB-OS exposes four tactical cybersecurity testing layers. Here is how they work and how to deploy them in a controlled environment:

### 📻 Module 1: Sub-1 GHz RF Signal Replay
*   **The Attack Concept:** This asset targets unencrypted fixed-code wireless communication links (such as legacy gate clickers, panic buttons, or basic garage door remotes). 
*   **How it Works:** When activated, the firmware configures the **TI CC1101** transceiver chip to listen on the universal **433.92 MHz** frequency band. It acts as a digital tape recorder—capturing the exact sequence of high/low radio pulses coming from a remote, saving that data matrix into local RAM memory (`signalBuffer`), and letting you blast that exact same wave back out to trick the target receiver.
*   **How to Deploy:** Select `Sub-GHz REPLAY`, hold the target remote close to the Hackbat antenna, and trigger it. Once the screen confirms a save, point the Hackbat at the receiver and click Select to run the replay exploit.

### 💳 Module 2: NFC UID Target Spoofing
*   **The Attack Concept:** This tool focuses on proximity access control points, testing how securely card readers validate electronic badge IDs.
*   **How it Works:** The onboard **NXP PN532** chip generates a localized 13.56 MHz electromagnetic field. When an ISO14443A card (like a hotel room card or a basic transit pass) enters this field, the Hackbat extracts its Unique Identifier hex code. Immediately after reading it, the script resets the chip into **Target Emulation Mode** (`nfc.AsTarget()`), causing the physical Hackbat hardware to mirror the target card's identity.
*   **How to Deploy:** Launch `NFC UID CLONER`, tap the target card against the loop antenna to copy it, and then place the Hackbat screen directly against the commercial wall reader to attempt access.

### ⌨️ Module 3: BadUSB Automated Keystroke Injection
*   **The Attack Concept:** This tool exploits hardware-level trust parameters by pretending to be an official USB keyboard connected to an unlocked operating system.
*   **How it Works:** The RP2040 forces the host computer's USB controller to register the Hackbat as a trusted Human Interface Device (HID). Because modern operating systems inherently trust keyboard strokes, the Hackbat can bypass security software, open up command execution lines (like Windows Run/CMD), and type out complex attack macros at superhuman speeds.
*   **How to Deploy:** Select `BadUSB ATTACK` on the menu, plug the USB cable into an unlocked laptop, wait for the machine to recognize the new device driver, and watch the automated execution string execute silently.

### 🌐 Module 4: Wi-Fi Coprocessor Link
*   **The Attack Concept:** This sets up a dedicated communication link to coordinate 2.4GHz network attacks.
*   **How it Works:** Because the main RP2040 cannot parse Wi-Fi packets natively, it leverages the secondary **ESP-12F (ESP8266)** chipset. Selecting this option opens up a high-speed UART serial bridge (`Serial1`), translating your button interactions on the main menu screen into real-time instruction streams sent straight to the network processor core.
