# Smart Home Automation System

An IoT-based Smart Home Automation System developed using Arduino UNO, ESP8266, environmental sensors, and servo motors as a Bachelor's Capstone Project in Telecommunications and Wireless Networks. The project combines real-time environmental monitoring, wireless communication, manual device control through a mobile application, and automated responses to improve home safety, convenience, and energy efficiency.

---

## Project Overview

This project presents the design and implementation of an intelligent home automation system based on Internet of Things (IoT) technologies. The system continuously monitors environmental conditions using multiple sensors and allows users to remotely monitor and manually control selected home devices through a mobile application.

In addition to manual control, the system performs automatic actions based on sensor readings. A servo-driven laundry drying rack is moved from the mobile application, which also shows the rain level, so the user can bring clothes indoors when it rains. The system also detects gas leaks, fire, motion, temperature, and ambient light conditions to enhance home safety and comfort.

---

## Key Features

- Remote monitoring through a mobile application
- Manual control of selected home devices
- Retractable laundry drying rack controlled from the mobile application
- Rain level shown in the mobile application
- Temperature monitoring
- Gas leak detection
- Flame detection
- Motion detection
- Automatic lighting control based on ambient light intensity
- Real-time LCD system status display
- Audible alarm notifications using buzzers
- Automatic emergency water pump activation
- Wireless communication using ESP8266

---

## Hardware Components

- Arduino UNO
- ESP8266 Wi-Fi Module
- DHT11 Temperature & Humidity Sensor
- MQ-2 Gas Sensor
- PIR Motion Sensor
- Flame Sensor
- Rain Sensor
- Three LDR Sensors
- Three Servo Motors
- LCD 20×4 I2C Display
- Relay Module
- Water Pump
- LEDs
- Two Buzzers

---

## Software & Technologies

- Arduino IDE
- Embedded C/C++
- Internet of Things (IoT)
- Embedded Systems
- Wireless Communication
- Sensor Integration
- Mobile Application Integration

---

## System Operation

The Arduino UNO continuously collects data from multiple environmental sensors and processes it according to predefined control logic.

Users can monitor system information and manually control supported devices through a mobile application connected via the ESP8266 Wi-Fi module.

The system also performs automatic actions without user intervention. For example:

- When the temperature is above 30 °C or gas is detected, the fan starts.
- When a gas leak or fire is detected, an audible alarm is activated. The water pump also starts when fire is detected.
- A light switches on automatically when it gets dark.
- Temperature and sensor states are continuously displayed on the LCD screen.

---

## Skills Demonstrated

- Internet of Things (IoT)
- Embedded Systems Design
- Arduino Programming
- Wireless Communication
- Sensor Integration
- Automation Systems
- Real-Time Monitoring
- Mobile Application Integration
- Problem Solving
- System Design

---

## Academic Information

Project Type: Bachelor's Capstone Project

Team: 3 students, led by Isra Bousba

Field: Telecommunications and Wireless Networks

Final Project Grade: 15.5 / 20

---

## Future Improvements

- Cloud data storage
- AI-based predictive maintenance
- Voice assistant integration
- Energy consumption optimization
- Advanced data analytics dashboard
---

## 🎥 Project Demonstration

Watch the complete project demonstration on YouTube:

▶️ https://youtu.be/82-5VDjDhzA

Or click the thumbnail below:

[![Watch the Demo](https://img.youtube.com/vi/82-5VDjDhzA/maxresdefault.jpg)](https://youtu.be/82-5VDjDhzA)
