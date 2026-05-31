# Offensive Modules User Manual

This page outlines the step-by-step operating procedures for launching tactical assessments using the HB-OS suite.

## 📻 1. Sub-GHz Signal Replay (Replay Attack)
1. Navigate the main menu interface using the **UP/DOWN** buttons to focus on `1. Sub-GHz REPLAY`.
2. Press **SELECT** to enter the module. The screen will display `Listening on 433MHz...`.
3. Press your target transmitter remote (e.g., a garage door clicker) near the Hackbat antenna.
4. Once the data matrix is cached, the screen will switch to show `SUCCESS: Signal Saved!`.
5. Point the Hackbat at the target receiver and press **SELECT** to transmit the cloned signal wave.
<img width="740" height="434" alt="image" src="https://github.com/user-attachments/assets/60971cdb-ab86-4b89-818b-2f92dd04fdd0" />


## 💳 2. NFC ID Spoofing (Target Cloning)
1. Select `2. NFC UID CLONER` from the operational main menu.
2. Hold a target security badge, tap-to-pay token, or hotel key card firmly against the Hackbat layout loop antenna.
3. The onboard PN532 chip will parse the card structure and display `Card cloned into memory!`.
4. The Hackbat will immediately transition into active target emulation mode. Hold the Hackbat screen against a commercial wall reader to attempt a spoofed clearance.
<img width="740" height="330" alt="image" src="https://github.com/user-attachments/assets/66445075-7a86-4577-aadd-20a4ebce53f0" />
<img width="555" height="555" alt="image" src="https://github.com/user-attachments/assets/33db7fc7-e3a3-4c14-87ff-0653d57f7ea6" />


## ⌨️ 3. BadUSB Automated Execution (HID Injection)
1. Identify a vulnerable target machine that is currently unlocked.
2. Select `3. BadUSB ATTACK` on your Hackbat menu, but **do not press select yet**.
3. Plug the Hackbat USB cable directly into the target machine.
4. Wait 4 seconds for the host computer operating system to mount the fake keyboard driver profiles.
5. Press the **SELECT** button on your Hackbat. The script will inject rapid keystroke macros to bypass mouse access and execute command lines.

<img width="740" height="416" alt="image" src="https://github.com/user-attachments/assets/604160a8-7b55-42df-a34a-d55c139e3ef9" />
