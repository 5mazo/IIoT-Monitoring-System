# IIoT-Monitoring-System

# 🌐 IIoT Monitoring System | TIA Portal + Node-RED + MQTT

This project showcases an Industrial Internet of Things (IIoT) application where a Siemens PLC is integrated with a modern data visualization platform (**Node-RED**) using the **MQTT protocol**. The system enables real-time monitoring of sensor data from the factory floor, making it ideal for smart manufacturing and Industry 4.0 applications.

## 🚀 Project Overview

- 📡 Real-time monitoring of industrial sensors.
- 🔗 Siemens PLC programmed in **TIA Portal**.
- 🧠 Data transmitted using **MQTT** – a lightweight, efficient messaging protocol.
- 🌐 **Node-RED** used for dashboard creation and visualization.
- 🧾 Scalable design for integrating more sensors and systems.

## ⚙️ System Components

- 🖥️ **Siemens PLC** – Main controller for collecting sensor values.
- 📟 **Sensors** – Provide live temperature, pressure, or other analog/digital readings.
- 📶 **MQTT Broker** – Handles message publishing and subscribing (e.g., Mosquitto).
- 🧩 **Node-RED** – Used to create real-time dashboards and manage data flows.
- 🧠 **TIA Portal** – Software used to program the Siemens PLC (S7-1200 or S7-1500).

## 🧠 System Functionality

1. The PLC collects sensor data from the factory floor.
2. PLC sends the data to an MQTT broker using MQTT client logic.
3. Node-RED subscribes to these MQTT topics.
4. Node-RED processes and displays data on a live web dashboard.
5. Optionally, Node-RED can send alerts or notifications based on thresholds.

## 📊 Node-RED Dashboard Features

- Real-time value display (e.g., temperature, pressure, etc.)
- Status indicators (normal, warning, critical)
- Historical trends (optional if database is integrated)
- Lightweight and browser-accessible interface

## 🧰 Tools & Technologies Used

- **TIA Portal** (PLC programming)
- **MQTT** (Communication protocol)
- **Node-RED** (Dashboard and logic flows)
- **Mosquitto** (MQTT broker - optional)
- **S7-1200 / S7-1500** Siemens PLC

## ✅ Key Benefits

- Enables remote monitoring of industrial sensors.
- Improves visibility and decision-making in real-time.
- Scalable and adaptable for smart factory environments.
- Low latency communication using MQTT.
