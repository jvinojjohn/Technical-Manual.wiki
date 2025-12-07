# Hardware Installation Guide: Titan-X Industrial Gateway
**Model:** TX-500 Series | **Doc ID:** HW-TX500-INST-01

## 1. Safety Information
**IMPORTANT:** Read all safety instructions before attempting to install or service this equipment.

> **⚠️ DANGER: ELECTRICAL HAZARD** > High voltage is present inside the chassis. Disconnect all power sources before removing the cover. Failure to do so may result in severe injury or death.

> **⚠️ CAUTION: ESD SENSITIVE** > This device contains electrostatic sensitive components. Always wear a grounded anti-static wrist strap when handling the hardware.

> **⚠️ WARNING: HOT SURFACE** > The heatsink on the rear panel may exceed 60°C (140°F) during operation. Allow the unit to cool for 10 minutes before touching.

---

## 2. Hardware Overview

### 2.1 Front Panel Interface
The front panel provides access to the status LEDs and the console port.

| ID | Component | Description |
| :--- | :--- | :--- |
| **1** | Power Button | Momentary switch. Press for 2s to power on/off. |
| **2** | Console Port | RJ45 Serial Console (RS-232). |
| **3** | SIM Slot | Standard SIM card slot for 4G/5G failover. |
| **4** | Reset Pinhole | Hold for 10s to restore factory defaults. |

### 2.2 LED Status Indicators

| LED Label | Color | State | Status Description |
| :--- | :--- | :--- | :--- |
| **PWR** | Green | Solid | Device is powered on and functioning normally. |
| | Red | Solid | Power supply fault detected. |
| | Off | Off | Device is powered off. |
| **SYS** | Blue | Blinking | System is booting or performing a firmware update. |
| | Blue | Solid | System is ready. |
| **ALM** | Amber | Solid | Minor alarm (Temperature warning or fan failure). |
| | Red | Blinking | Critical alarm (System overheat). |

---

## 3. Installation Procedures

### 3.1 Tools Required
* Phillips #2 Screwdriver
* Anti-static wrist strap
* Torque driver (adjustable to 5.0 in-lbs)

### 3.2 DIN Rail Mounting
The TX-500 is designed to be mounted on a standard TS-35 DIN rail.

1.  Attach the DIN rail bracket to the rear of the device using the four provided M3 screws.
    * **Torque Spec:** Tighten screws to **4.5 in-lbs (0.5 Nm)**.
2.  Hook the top lip of the bracket onto the top edge of the DIN rail.
3.  Push the bottom of the device towards the rail until the bracket snaps into place.
4.  Verify the device is secure by gently pulling it top-to-bottom.

### 3.3 Grounding the Chassis
To ensure electromagnetic compatibility (EMC) and safety:

1.  Locate the grounding stud (marked with the earth symbol ⏚) on the side panel.
2.  Crimp a ring lug onto a **14 AWG** grounding wire.
3.  Secure the lug to the stud using the provided M4 nut and washer.
4.  Connect the other end of the wire to the facility's earth ground.

---

## 4. Connector Pinouts

### 4.1 RS-232 Console Port (RJ45)
Use a standard Cisco-style rollover cable to connect to the console.

| Pin | Signal | Direction | Description |
| :--- | :--- | :--- | :--- |
| **1** | RTS | Output | Request to Send |
| **2** | DTR | Output | Data Terminal Ready |
| **3** | TXD | Output | Transmit Data |
| **4** | GND | - | Ground |
| **5** | GND | - | Ground |
| **6** | RXD | Input | Receive Data |
| **7** | DSR | Input | Data Set Ready |
| **8** | CTS | Input | Clear to Send |

---

## 5. Technical Specifications

| Feature | Specification |
| :--- | :--- |
| **Input Voltage** | 12 - 48 VDC (Redundant inputs) |
| **Power Consumption** | 15W (Max) |
| **Operating Temp** | -40°C to +75°C (-40°F to +167°F) |
| **Dimensions** | 150mm x 100mm x 45mm |
| **Weight** | 0.8 kg (1.76 lbs) |