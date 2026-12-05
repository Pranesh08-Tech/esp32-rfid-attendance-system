# esp32-rfid-attendance-system
# ESP32 Automatic RFID Attendance System

An automatic RFID attendance system built with **ESP32**, **MFRC522 (13.56 MHz)**, **0.96" I2C OLED**, and a **buzzer**, using Wi-Fi NTP for date and time instead of an external RTC module.

## Simulation & Hardware
- **Live Wokwi Simulation:** [Open Wokwi Project](https://wokwi.com/projects/482554831323353089)
- **Hardware:** ESP32, MFRC522 RFID Reader + Card/Tag, 128x64 I2C OLED (SSD1306), Active Buzzer, Breadboard

## Pin Connections
- **MFRC522:** `3.3V` -> `3V3`, `GND` -> `GND`, `SDA` -> `GPIO 5`, `SCK` -> `GPIO 18`, `MOSI` -> `GPIO 23`, `MISO` -> `GPIO 19`, `RST` -> `GPIO 4`
- **OLED (I2C):** `VCC` -> `3V3`, `GND` -> `GND`, `SDA` -> `GPIO 21`, `SCL` -> `GPIO 22`
- **Buzzer:** `+` -> `GPIO 15`, `-` -> `GND`
