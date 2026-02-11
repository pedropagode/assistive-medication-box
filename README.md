# 📦 Assistive Medication Box

*Accessible Embedded System for Medication Adherence*

**Final Course Project (TCC)** – Electronics Technical Course
 ETEC Lauro Gomes • 2025

------

## 🎬 Project Demonstration

▶️ **Live demonstration of the system working:**
 https://youtu.be/DHLaOhzLl80

------

## 📌 Project Summary (Quick Overview)

The **Assistive Medication Box** is an embedded assistive technology system designed to help users correctly follow medication schedules. It reduces human error by combining **programmable alarms**, **visual guidance**, and a **wireless vibrating wristband**.

The project focuses on **reliability, user safety, accessibility, and low-cost hardware**, making it suitable for domestic use by elderly users or individuals with cognitive or sensory limitations.

------

## 🧠 Problem Statement

Medication non-adherence is a recurring issue in healthcare.
 Missed doses, incorrect timing, and medication confusion often occur due to:

- Memory difficulties
- Sensory limitations (hearing loss)
- Complex medication routines

This project addresses these issues through **automation and redundant alert systems**.

------

## 🎯 Project Objective

Design and implement a **secure, intuitive, and accessible embedded system** that:

- Promotes user autonomy
- Reduces medication administration errors
- Ensures confirmation of medication intake

------

## ⚙️ Core Features

- ⏰ Programmable medication alarms
- 💡 LED-guided compartment indication
- 📟 3.5" IPS touchscreen interface
- 📡 Wireless communication using ESP-NOW
- 📳 Vibrating wristband for tactile alerts
- ✅ Automatic confirmation via reed switch detection

------

## 🧩 System Architecture

### Main Medication Box

- Arduino Mega (control logic)
- ESP8266 (wireless communication)
- DS3231 RTC (time accuracy)
- 3.5" IPS Touch Display (user interface)
- LEDs for visual guidance
- Reed switches for compartment state detection

### Wearable Wristband

- ESP32-C3 Mini
- DC vibration motor
- Transistor-based motor driver
- 3.7V lithium battery with voltage regulation
- Protective diode for reverse voltage

------

## 📡 Communication Strategy

The system uses **ESP-NOW**, a low-latency, peer-to-peer wireless protocol.

**Why ESP-NOW?**

- No router dependency
- Minimal latency
- Low power consumption
- Reliable communication for wearable devices

This makes the system robust even in unstable network environments.

------

## 🔄 Operational Flow

1. RTC triggers alarm at scheduled time
2. Correct compartment LED is activated
3. Wristband begins vibrating
4. User opens the indicated compartment
5. Reed switch confirms the action
6. System logs medication as taken
7. Wristband vibration stops

------

## 🛡️ Safety, Reliability & Consumer Protection

The system was engineered with safety-first principles:

- Current-limiting resistors protect LEDs
- Transistors isolate motors from microcontrollers
- Diodes prevent reverse voltage damage
- Capacitors prevent false sensor triggering
- All components operate within rated limits

⚠️ **This project is not a certified medical device and is intended for assistive and educational purposes.**

------

## 💻 Programming & Technologies

- **C / C++ (Arduino Framework)**
- **ESP-NOW (Espressif)**
- Embedded systems programming
- Hardware-software integration
- Prototyping and circuit validation

------

## 📂 Repository Structure

```
📦 assistive-medication-box
 ┣ 📁 firmware
 ┃ ┣ 📁 main_box
 ┃ ┗ 📁 wristband
 ┣ 📁 images
 ┣ 📄 LICENSE.md
 ┗ README.md
```

------

## 👨‍💻 Project Roles & Contributors

### **Lead Embedded & Software Developer**

**Pedro Antônio da Nóbrega Silva**

- Firmware architecture and implementation
- Microcontroller programming (Arduino, ESP32, ESP8266)
- ESP-NOW wireless communication
- Alarm logic and confirmation system
- Hardware-software integration

### Team Members

- Davi Silva Machado
- Igor de Oliveira Marescalchi
- Kauê Dantas Pereira
- Leonardo da Silva Pereira
- Lucas Souza de Castro Menezes
- Vitor Soares Tolentino

------

## 📜 License

This project is protected under a **custom restricted license**.
 Any use, modification, or distribution is **prohibited before January 1st, 2027**.

See `LICENSE.md` for full legal terms.
