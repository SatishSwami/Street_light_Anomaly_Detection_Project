# 🌃 Smart Street Light Monitoring and Control System using STM32, BH1750 & NanoEdge AI

![STM32](https://img.shields.io/badge/STM32-F411RE-blue)
![Embedded C](https://img.shields.io/badge/Embedded_C-Language-green)
![I2C](https://img.shields.io/badge/I2C-Communication-orange)
![UART](https://img.shields.io/badge/UART-Debugging-yellow)
![NanoEdge AI](https://img.shields.io/badge/NanoEdge_AI-Embedded_AI-red)
![IoT](https://img.shields.io/badge/IoT-Real_Time_Monitoring-purple)
![Git](https://img.shields.io/badge/Git-Version_Control-black)
![GitHub](https://img.shields.io/badge/GitHub-Repository-lightgrey)

---

## 📌 Project Overview

This project implements a **real-time light monitoring and intelligent street lighting system** using the **BH1750 Digital Light Sensor**, **STM32 Nucleo-F411RE**, and **NanoEdge AI**.

The system continuously measures ambient light intensity in lux, analyzes environmental brightness conditions, and simulates automatic street light control using an onboard LED. NanoEdge AI is integrated to learn normal lighting patterns and detect abnormal environmental variations.

The project demonstrates concepts in:

* Embedded Systems
* Embedded AI / TinyML
* Sensor Interfacing
* Firmware Development
* Real-Time Monitoring
* Intelligent Lighting Systems
* I2C & UART Communication

---

# 🎯 Problem Statement

Design a real-time light monitoring system using the BH1750 sensor for analyzing environmental brightness and enabling intelligent control of street lighting systems.

---

# 🚀 Objectives

* Interface BH1750 with STM32 using I2C communication.
* Monitor ambient light intensity in real time.
* Classify lighting conditions such as Day, Evening, and Night.
* Simulate automatic street light control using onboard LED.
* Utilize NanoEdge AI for anomaly detection and intelligent monitoring.

---

# ✨ Key Features

✅ Real-time Lux Measurement

✅ BH1750 Digital Sensor Integration

✅ STM32 Firmware Development

✅ I2C Communication

✅ UART Data Logging

✅ NanoEdge AI Integration

✅ Anomaly Detection

✅ Intelligent Street Light Simulation

✅ Low Power Embedded Processing

---

# 🏗 Hardware Architecture

```text
           Ambient Light
                  │
                  ▼
          ┌────────────────┐
          │ BH1750 Sensor  │
          └────────────────┘
                  │
            I2C Protocol
         (PB8=SCL, PB9=SDA)
                  │
                  ▼
      ┌───────────────────────┐
      │ STM32 Nucleo F411RE   │
      └───────────────────────┘
          │              │
          │              │
          ▼              ▼
      NanoEdge AI     UART Debug
          │
          ▼
    LED Control Logic
          │
          ▼
 Street Light Simulation
```

# 🔧 Hardware Components

| Component           | Description                    |
| ------------------- | ------------------------------ |
| STM32 Nucleo-F411RE | Main Microcontroller           |
| BH1750              | Digital Light Intensity Sensor |
| USB Cable           | Programming & UART             |
| Onboard LED         | Street Light Simulation        |

---

# 💻 Software Stack

| Software           | Purpose                      |
| ------------------ | ---------------------------- |
| STM32CubeIDE       | Firmware Development         |
| STM32CubeMX        | Peripheral Configuration     |
| NanoEdge AI Studio | Embedded AI Model Generation |
| Embedded C         | Firmware Programming         |
| HAL Drivers        | Peripheral Abstraction Layer |

---

# 📂 Project Structure

```text
Smart-Street-Light-System/
│
├── Core/
│   ├── Inc/
│   ├── Src/
│
├── Drivers/
│
├── BH1750/
│   ├── bh1750.c
│   ├── bh1750.h
│
├── NanoEdgeAI/
│
├── Dataset/
│
├── Images/
│
├── README.md
│
└── .gitignore
```

---

# 🔌 Circuit Connections

| BH1750 Pin | STM32 Pin |
| ---------- | --------- |
| VCC        | 3.3V      |
| GND        | GND       |
| SDA        | PB9       |
| SCL        | PB8       |

Communication Mode:

```text
BH1750 ↔ STM32
I2C1
PB8 → SCL
PB9 → SDA
```

---

# ⚙ STM32CubeMX Configuration

### I2C Configuration

* I2C1 Enabled
* PB8 → SCL
* PB9 → SDA
* Clock Speed: 100 kHz

### UART Configuration

* USART2 Enabled
* Baud Rate: 115200
* 8 Data Bits
* No Parity
* 1 Stop Bit

---

# 🤖 NanoEdge AI Workflow

```text
Project Setup
      │
      ▼
Signal Collection
      │
      ▼
Benchmark
      │
      ▼
Validation
      │
      ▼
Deployment
```

### Process

1. Collect sensor data.
2. Preprocess signals.
3. Generate AI libraries.
4. Benchmark multiple models.
5. Select best-performing model.
6. Validate with unseen data.
7. Deploy on STM32.

---

# 📊 Dataset Information

| Parameter | Value                 |
| --------- | --------------------- |
| Source    | Real-Time BH1750 Data |
| Samples   | 100                   |
| Feature   | Light Intensity (Lux) |
| Data Type | Time Series           |

### Preprocessing

* Signal Normalization
* Feature Extraction
* Windowing

---

# ⚡ How It Works

1. BH1750 measures ambient light intensity.
2. Sensor sends lux values to STM32 through I2C.
3. STM32 processes incoming data.
4. NanoEdge AI learns normal lighting patterns.
5. System detects anomalies.
6. LED simulates automatic street light control.
7. UART transmits real-time monitoring data.

---

# 🧠 Embedded AI Pipeline

```text
Sensor Data
     │
     ▼
Preprocessing
     │
     ▼
Feature Extraction
     │
     ▼
NanoEdge AI Learning
     │
     ▼
Anomaly Detection
     │
     ▼
Decision Logic
     │
     ▼
Street Light Control
```

---

# 🛠 Installation & Setup

### Clone Repository

```bash
git clone https://github.com/yourusername/smart-street-light-system.git
cd smart-street-light-system
```

### Open Project

```text
STM32CubeIDE
→ Import Existing Project
→ Select Project Folder
```

---

# ⚡ Build & Flash

1. Connect STM32 Nucleo Board.
2. Build Project.

```bash
Ctrl + B
```

3. Flash Firmware.

```bash
Run → Debug
```

4. Open Serial Terminal.

```text
Baud Rate: 115200
```

---

# 📖 Usage Guide

* Power ON STM32.
* Expose BH1750 to varying light levels.
* Observe lux readings through UART.
* Monitor NanoEdge AI behavior.
* Observe LED state changes based on light conditions.

---

# 🖥 Serial Monitor Output

```text
Lux: 45.20
Condition: Night
Street Light: ON

Lux: 250.30
Condition: Evening
Street Light: DIM

Lux: 850.40
Condition: Day
Street Light: OFF
```

---

# 📈 Results

* Successful BH1750 integration.
* Real-time lux monitoring achieved.
* Reliable I2C communication established.
* NanoEdge AI benchmark completed.
* Anomaly detection validated.
* Street light simulation implemented.

---

# 📸 Screenshots

## STM32CubeMX Configuration

```text
[Insert Screenshot]
```

## NanoEdge AI Benchmark

```text
[Insert Screenshot]
```

## Validation Results

```text
[Insert Screenshot]
```

## Serial Output

```text
[Insert Screenshot]
```

---

# 🚧 Challenges & Solutions

| Challenge                  | Solution                          |
| -------------------------- | --------------------------------- |
| Stable sensor readings     | Added sampling delay              |
| I2C communication setup    | Proper pull-up configuration      |
| AI model selection         | NanoEdge Benchmarking             |
| Real-time data acquisition | Efficient firmware implementation |

---

# 📊 Performance Metrics

| Metric                 | Value           |
| ---------------------- | --------------- |
| Samples Collected      | 100             |
| Communication Protocol | I2C             |
| UART Baud Rate         | 115200          |
| AI Framework           | NanoEdge AI     |
| Sensor Resolution      | Lux Measurement |

---

# 🔮 Future Enhancements

* Relay-based real street light control
* PWM brightness control
* IoT dashboard integration
* MQTT communication
* Cloud analytics
* Solar-powered implementation
* Wireless sensor networking
* Predictive maintenance using Edge AI

---

# 💡 Skills Demonstrated

### Embedded Systems

* STM32 Development
* Firmware Programming
* HAL Drivers
* Peripheral Configuration

### Communication Protocols

* I2C
* UART

### Embedded AI

* NanoEdge AI
* TinyML Concepts
* Anomaly Detection

### Software Engineering

* Debugging
* Version Control
* Embedded Architecture Design

### IoT

* Sensor Interfacing
* Real-Time Monitoring
* Intelligent Automation

---

# 🎓 Learning Outcomes

* Embedded firmware development
* Sensor integration techniques
* Embedded AI deployment
* Communication protocol implementation
* Real-time system design
* Intelligent control systems

---

# 🌍 Applications

* Smart Street Lighting
* Smart Cities
* Environmental Monitoring
* Building Automation
* Energy Management Systems
* Security Monitoring

---

# 👨‍💻 Author

**Satish Swami**

Electronics & Telecommunication Engineering
MIT Academy of Engineering, Pune

GitHub: https://github.com/yourusername

LinkedIn: https://linkedin.com/in/yourprofile

---

# 📄 License

This project is licensed under the MIT License.

```text
Copyright (c) 2026 Satish Swami

Permission is hereby granted, free of charge,
to any person obtaining a copy of this software
and associated documentation files.
```
