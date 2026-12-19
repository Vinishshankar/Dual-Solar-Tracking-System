# 🌞 Dual Solar Tracking System

## Overview
The **Dual Solar Tracking System** is an Arduino-based project that automatically tracks the position of the sun using two axes (horizontal and vertical). The system uses **Light Dependent Resistors (LDRs)** to detect the direction of maximum sunlight and **servo motors** to adjust the solar panel accordingly. This improves the efficiency of solar energy generation compared to a fixed solar panel.

---

## Features
- ☀️ Automatic dual-axis solar tracking
- 🔆 Real-time sunlight detection using LDR sensors
- 🤖 Arduino Uno based control system
- ⚙️ Two servo motors for horizontal and vertical movement
- 📈 Higher energy efficiency than fixed solar panels
- 💡 Low-cost and easy-to-build prototype

---

## Components Required
- Arduino Uno
- Solar Panel
- 4 × LDR Sensors
- 2 × Servo Motors (SG90/MG996R)
- 10 kΩ Resistors
- Breadboard
- Jumper Wires
- Power Supply

---

## Working Principle
1. Four LDR sensors continuously measure sunlight intensity.
2. The Arduino compares the values received from the sensors.
3. If one side receives more light, the controller rotates the corresponding servo motor.
4. One servo controls the **horizontal (azimuth)** movement.
5. The other servo controls the **vertical (elevation)** movement.
6. The panel continuously aligns itself with the sun to maximize power generation.

---

## Project Structure

```text
Dual-Solar-Tracking-System/
│── README.md
│── LICENSE
│── .gitignore
│── Arduino_Code/
│── Circuit_Diagram/
│── Documentation/
└── images/
```

---

## Advantages
- Increases solar energy output by up to **25–40%**
- Better utilization of available sunlight
- Fully automatic operation
- Suitable for renewable energy applications

---

## Applications
- Solar Power Plants
- Smart Irrigation Systems
- Street Lighting
- Remote Monitoring Systems
- Renewable Energy Projects

---

## Future Improvements
- IoT-based remote monitoring
- Battery charging management
- MPPT (Maximum Power Point Tracking)
- Weather monitoring integration
- Mobile app for live monitoring

---

## Author
**Vinish S**

B.E. Electronics and Communication Engineering (ECE)

KPR Institute of Engineering and Technology

---

## License
This project is licensed under the **MIT License**.
