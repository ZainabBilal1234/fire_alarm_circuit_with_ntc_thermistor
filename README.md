<h1 align="center">🔥 fire_alarm_circuit_with_ntc_thermistor</h1>
<h3 align="center">Proteus 8 Professional Digital Electronics Project ⚡</h3>
<p align="center">
  <img src="https://readme-typing-svg.herokuapp.com?color=00F7FF&center=true&vCenter=true&lines=Temperature-Triggered+Fire+Alarm;NTC+Thermistor+Sensing+Circuit;BC547+Transistor+Switching;Buzzer+Alert+System;Proteus+8+Professional+Simulation" />
</p>

---

# 📌 Project Overview
This project demonstrates the design and simulation of a **temperature-triggered fire alarm circuit** using **Proteus 8 Professional**. The circuit uses an **NTC thermistor (RT1)** as a heat sensor, a **BC547 transistor (Q1)** as the switching element, and a **buzzer (BUZ1)** as the alarm output — sounding an alert automatically once the sensed temperature rises past a threshold.

---

# 📖 Description
The simulation explores core analog-to-digital interfacing concepts such as:

* Temperature sensing using a negative temperature coefficient (NTC) thermistor
* Voltage-divider biasing set by a potentiometer (RV1)
* Transistor switching to drive a high-current output load
* Threshold-based alarm activation

As the surrounding temperature increases, the resistance of the NTC thermistor RT1 decreases, changing the voltage at the base of transistor Q1 (BC547). The potentiometer RV1 sets the sensitivity/trigger threshold of the circuit. Once the base voltage crosses the transistor's turn-on threshold, Q1 switches on and drives current through the 20k current-limiting resistor to activate the buzzer BUZ1, sounding the fire alarm.

The simulation captures the circuit's live temperature readout (in °C) on the thermistor as it is manually varied, demonstrating the alarm's response as the simulated temperature rises toward the trip point.

---

# 🛠 Technologies Used
* Proteus 8 Professional (Schematic Capture & Simulation)
* NTC Thermistor (RT1) — temperature sensing
* BC547 NPN Transistor (Q1) — switching element
* Potentiometer (RV1, 1k) — threshold/sensitivity adjustment
* 20k Resistor — current limiting for base drive
* Buzzer (BUZ1) — audible alarm output
* 9V Battery (BAT1) — power supply
* Analog Sensor Interfacing

---

# 📂 Repository Files
| File Name                                                    | Description                                          |
| ------------------------------------------------------------ | ----------------------------------------------------- |
| `Fire_Alarm_Circuit_Project_Report.docx`                       | Complete detailed project report                       |
| `README.md`                                                   | Project documentation                                  |

---

# 📊 Features
✔ NTC Thermistor-Based Temperature Sensing
✔ Adjustable Trigger Threshold via Potentiometer
✔ BC547 Transistor Switching Stage
✔ Automatic Buzzer Activation on High Temperature
✔ Real-Time Temperature Readout in Simulation
✔ Simple, Low-Cost Analog Alarm Design

---

# 🚀 Applications
* Home and Office Fire/Overheat Detection
* Industrial Temperature Monitoring Alarms
* Kitchen and Appliance Safety Circuits
* Embedded Sensor Interfacing Education
* Low-Cost Analog Alarm System Design

---

# 👩‍💻 Author
## Zainab Bilal
Electrical Engineering Student ⚡

### Interests
* MATLAB Simulations
* Signal Processing
* PCB Design
* Embedded Systems

---

# ⭐ Project Output
The project successfully demonstrates a working fire alarm circuit in which the NTC thermistor RT1 senses rising temperature, the BC547 transistor Q1 switches on at the threshold set by potentiometer RV1, and the buzzer BUZ1 sounds reliably — confirming correct temperature-triggered alarm behavior in simulation.

---

<p align="center">
  ⭐ Thanks for visiting this repository ⭐
</p>
