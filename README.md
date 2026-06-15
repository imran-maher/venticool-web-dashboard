# Venticool: Automated Thermal Control System Interface

Venticool is a professional, full-stack IoT telemetry and control platform designed to interface with an Arduino-based automation controller over Bluetooth Classic (SPP). The system handles automated thermal profiles, tracking dual-track actuator fan speeds (PWM) and independent 1-Wire DS18B20 temperature matrices.

## 🛠️ System Architecture

* **Frontend:** Standalone HTML5 dashboard utilizing the native **Web Serial API** to securely stream, decode, and visualize raw 15-second hardware JSON frames directly in the browser.
* **Backend (Planned Engine):** Modular Python architecture built with **FastAPI** and **SQLite** for robust, persistent data logging and outbound command orchestration.
* **Hardware Layer:** Arduino Microcontroller linked with an **HC-05 Bluetooth Module** broadcasting structured metric matrices.

## 📊 Telemetry Data Protocol

The inbound telemetry frame utilizes a strict single-line JSON schema:

```json
{
  "time": "YYYY-MM-DD HH:MM:SS",
  "connected": 1,
  "air_in_mode": "AUTO_OR_MANUAL",
  "exhaust_mode": "AUTO_OR_MANUAL",
  "air_in_spd": 0_TO_255,
  "exhaust_spd": 0_TO_255,
  "sys_avg": 0.0,
  "air_in": { "addr": "16_CHAR_HEX", "status": "STATUS_STRING", "temp": 0.0 },
  "air_out": { "addr": "16_CHAR_HEX", "status": "STATUS_STRING", "temp": 0.0 },
  "cabin": { "addr": "16_CHAR_HEX", "status": "STATUS_STRING", "temp": 0.0 },
  "comp": { "addr": "16_CHAR_HEX", "status": "STATUS_STRING", "temp": 0.0 }
}