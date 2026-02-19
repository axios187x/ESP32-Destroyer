# 💥 ESP32 Destroyer

*A heavily modified, offensively optimized fork of the original [esp32-div](https://github.com/cifertech/esp32-div) developed by CiferTech.*

## 📋 Sitrep (Overview)
The **ESP32 Destroyer** is a tactical network auditing and penetration testing multi-tool built on the ESP32 architecture. This fork strips away the bloat and refines the interface for rapid field deployment, focusing heavily on expanded attack vectors, rapid payload execution, and streamlined hardware integration. 

Whether you are sweeping for targets, spoofing signals, or auditing network integrity, the Destroyer is built to execute the mission efficiently.

## 🛠️ The Destroyer Modifications (What's New)
This Area of Operations has been completely overhauled by AxxHelll. Key modifications from the original framework include:

* **Tactical UI/UX Overhaul:** Streamlined graphical interface utilizing custom icons (nuke, jammer, spoofer) for rapid target acquisition and execution in the field.
* **Enhanced Wireless Attack Vectors:** Integrated specific operational scripts for Deauth sweeps, Beacon spamming, and comprehensive Packet Monitoring.
* **Multi-Protocol Offensive Capabilities:** Upgraded and customized modules for:
  * Sub-GHz transmission and replay.
  * BLE (Bluetooth Low Energy) jamming and spoofing.
  * BadUSB / Rubber Ducky payload delivery execution.
* **Hardware & PCB Integrations:** Restructured pinouts and display drivers to support customized ESP32 shields and touch-screen interfaces (`TFT_eSPI` integrations).

## ⚙️ Deployment & Installation
1. Clone this repository to your local machine.
2. Ensure you have the proper libraries installed in your Arduino IDE / PlatformIO environment (e.g., `TFT_eSPI`, `SmartRC-CC1101-Driver-Lib`).
3. Open `ESP32-Destroyer.ino` (formerly `ESP32-DIV.ino`).
4. Configure your specific `User_Setup.h` inside the TFT library to match your display hardware.
5. Compile and flash to your ESP32 target board. 

## 🎖️ Credits & Acknowledgments
* **Original Architecture:** Massive respect to CiferTech for the foundational `esp32-div` code. The core execution logic, base menu rendering, and original framework belong entirely to them. 
* **Customizations & Enhancements:** UI/UX redesign, specific offensive payload integration, custom graphics, and workflow optimizations developed by AxxHelll.

## 📄 License
This project operates under the **MIT License**. See the `LICENSE` file for full details.
