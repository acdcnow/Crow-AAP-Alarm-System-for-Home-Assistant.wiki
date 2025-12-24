Here is the updated **Wiki Home** page in Markdown. I have organized it to clearly distinguish between the **Current Version (v1.2.8+)** and the **Legacy Versions (Pre-1.2.8)** to avoid confusion for new users.

```markdown
# Welcome to the Crow / AAP Alarm System Integration Wiki

This is the official documentation for the **Home Assistant Crow / AAP IP Module Integration**.

This integration allows you to connect **Crow Runner 8/16**, **Arrowhead Alarm Products (AAP)**, and compatible alarm systems directly to Home Assistant using the **IP Module (ESIM/TCP)**.

---

## 🚀 Current Version (v1.2.8 and higher)
*Recommended for all new installations.*

This version features a **Monolithic Local Controller** architecture. It does **not** require external Python libraries (removes dependency on `pycrowipmodule`) and features improved connection stability, keypad emulation, and local push updates.

### 🔹 [Developer Documentation (v1.2.8+)](https://github.com/acdcnow/Crow-AAP-Alarm-System-for-Home-Assistant/wiki/Developer-Documentation:-Crow-AAP-IP-Module-Integration-Version-1.2.8-and-higher)
**For Users & Integrators.**
* **Installation & Setup:** How to install the custom component.
* **Configuration Flow:** Step-by-step guide to the UI wizard (Areas, Zones, Relays).
* **Entity Overview:** Explanation of the Alarm Panel, Binary Sensors, and Switches.
* **Troubleshooting:** Common issues and log interpretation.

### 🔹 [Technical Design Document (v1.2.8+)](https://github.com/acdcnow/Crow-AAP-Alarm-System-for-Home-Assistant/wiki/Technical-Design-Document:-Crow-AAP-IP-Module-Integration-for-Version-1.2.8-and-higher)
**For Developers & Contributors.**
* **Architecture:** Deep dive into the `CrowIPAlarmPanel` class and TCP Direct Socket logic.
* **Protocol Specification:** Detailed reference of the ASCII protocol handling (e.g., `ZO`, `ZC`, `AR`, `EX`).
* **State Management:** How the internal state machine handles data flow.
* **Code Structure:** File breakdown (`crow_service.py`, `__init__.py`, etc.).

---

## 🏛️ Legacy Versions (Pre-1.2.8)
*For users running older releases relying on external dependencies.*

These versions rely on the external `pycrowipmodule` library. Documentation is preserved here for historical reference and for users who have not yet upgraded.

### 🔸 [Developer & Technical Reference Guide (Legacy)](https://github.com/acdcnow/Crow-AAP-Alarm-System-for-Home-Assistant/wiki/Developer-&-Technical-Reference-Guide)
* Original reference guide for older integration structures.

### 🔸 [Technical Design Document (Legacy)](https://github.com/acdcnow/Crow-AAP-Alarm-System-for-Home-Assistant/wiki/Technical-Design-Document:-Crow-AAP-IP-Module-Integration)
* Architecture and design notes for the dependency-based implementation.

---

## ⚡ Quick Start (Current Version)

1.  **Install:** Copy the `custom_components/crowipmodule` folder to your Home Assistant `config` directory (or use HACS).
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

```

### Next Step

Would you like me to update the **Readme.md** file for your repository to match this new structure as well?