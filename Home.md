# Welcome to the Crow / AAP Alarm System Integration Wiki

This is the official documentation for the **Home Assistant Crow / AAP IP Module Integration** (Version 1.2.8 and higher).

This integration allows you to connect **Crow Runner 8/16**, **Arrowhead Alarm Products (AAP)**, and compatible alarm systems directly to Home Assistant using the **IP Module (ESIM/TCP)**.

## 🚀 Key Features

* **Local Push Updates:** Instant feedback for zone changes, alarms, and system status via a persistent TCP socket.
* **Direct Integration:** No external Python libraries required (removes dependency on `pycrowipmodule`).
* **Keypad Emulation:** Accurately simulates physical keypad presses (Code + Command + Enter) for reliable arming/disarming.
* **Robust Connectivity:** Built-in auto-reconnection logic handles network drops and socket timeouts gracefully.
* **UI Configuration:** Full setup via Home Assistant Config Flow (no YAML required).
* **Multi-Language Support:** Localized for English, German, Spanish, Italian, and French.

---

## 📚 Documentation

Please select the appropriate guide below based on your needs.

### 🔹 [Developer Documentation](https://github.com/acdcnow/Crow-AAP-Alarm-System-for-Home-Assistant/wiki/Developer-Documentation:-Crow-AAP-IP-Module-Integration-Version-1.2.8-and-higher)
**Target Audience:** Users, Integrators, and Developers.
* **Installation & Setup:** How to install the custom component.
* **Configuration Flow:** Step-by-step guide to the UI wizard (Areas, Zones, Relays).
* **Entity Overview:** Explanation of the Alarm Panel, Binary Sensors, and Switches.
* **Troubleshooting:** Common issues and log interpretation.

### 🔹 [Technical Design Document](https://github.com/acdcnow/Crow-AAP-Alarm-System-for-Home-Assistant/wiki/Technical-Design-Document:-Crow-AAP-IP-Module-Integration-for-Version-1.2.8-and-higher)
**Target Audience:** Contributors and Advanced Developers.
* **Architecture:** Deep dive into the `CrowIPAlarmPanel` class and TCP Direct Socket logic.
* **Protocol Specification:** Detailed reference of the ASCII protocol handling (e.g., `ZO`, `ZC`, `AR`, `EX`).
* **State Management:** How the internal state machine handles data flow and signal dispatching.
* **Code Structure:** File breakdown (`crow_service.py`, `__init__.py`, etc.).

---

## ⚡ Quick Start

1.  **Install:** Copy the `custom_components/crowipmodule` folder to your Home Assistant `config` directory (or use HACS if available).
2.  **Restart:** Restart Home Assistant.
3.  **Add Integration:** Go to **Settings > Devices & Services > Add Integration** and search for **Crow IP Module**.
4.  **Configure:** Follow the wizard to define your Areas, Output Names, Zone Count, and Zone Types.
5.  **Connect:** Enter the IP Address and Port (default `5002`) of your Alarm IP Module.

---

### 📦 Supported Hardware
* Crow Runner 8
* Crow Runner 16
* Arrowhead Alarm Products (AAP) ESIM/IP Module

*Project maintained by [acdcnow](https://github.com/acdcnow).*