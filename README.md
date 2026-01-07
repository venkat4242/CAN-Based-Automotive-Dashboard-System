# CAN-Based-Automotive-Dashboard-System
Designed a CAN-based automotive dashboard to display vehicle speed, RPM, gear position, and indicator status using a microcontroller and CAN communication.
# CAN-Based Automotive Dashboard System

## 📌 Project Overview
The **CAN-Based Automotive Dashboard System** is an embedded systems project designed to display real-time vehicle parameters using the **CAN (Controller Area Network) protocol**.  
This project simulates an automotive instrument cluster that shows **vehicle speed, RPM, gear position, and indicator status** on a display.

The main goal of this project is to understand **CAN communication**, automotive data exchange, and real-time embedded system behavior.

## 🚗 Features
- Displays **vehicle speed**
- Displays **engine RPM**
- Shows **gear position**
- Indicates **left and right turn indicators**
- Real-time data update using **CAN protocol**
- Reliable communication between CAN nodes

## 🛠️ Hardware Used
- **PIC18F4580 Microcontroller** (with built-in CAN module)
- **CAN Transceiver** (e.g., MCP2551)
- **16×2 LCD Display**
- LEDs (Indicators)
- Power Supply
- Connecting Wires

## 💻 Software & Tools
- **Embedded C**
- **MPLAB IDE**
- **XC8 Compiler**
- **CAN Protocol**
- **Proteus / Hardware setup** (if applicable)

## 🔗 Communication Protocol
- **CAN (Controller Area Network)**
  - Used to transmit vehicle parameters like speed, RPM, and gear position
  - Supports reliable, real-time automotive communication
  - Message-based communication with identifiers

## ⚙️ Working Principle
1. One CAN node acts as a **data transmitter**, sending vehicle parameters.
2. The **PIC18F4580** receives CAN messages.
3. Received data is decoded based on CAN IDs.
4. The decoded values are displayed on the **LCD dashboard**.
5. Indicators are controlled based on CAN message status.

## 📊 Applications
- Automotive Instrument Clusters
- Vehicle Monitoring Systems
- Automotive Embedded Systems Training
- CAN Protocol Learning & Testing

## 🎯 Learning Outcomes
- Understanding of **CAN bus architecture**
- Hands-on experience with **PIC18F4580 CAN module**
- Real-time embedded system design
- Interfacing LCD and indicators
- Debugging CAN communication issues

- ⚠️ Challenges & Learnings

Challenges:

Configuring PIC18F4580 peripherals (CAN, timers, interrupts)
Handling gear position changes and RPM calculation
CAN transmit and receive issues
Displaying correct values on CLCD
LED blinking and direction indication timing

Learnings:

CAN protocol transmit/receive handling
Peripheral configuration on PIC18F4580
RPM calculation using timers
CLCD interfacing and data formatting
Debugging embedded hardware and firmware issues
##
