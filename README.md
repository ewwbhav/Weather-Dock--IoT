# 🌦️ Pico Weather System: Indoor & Outdoor Twin Docks

A complete IoT weather monitoring system consisting of two units: a **Terrace Station (Outdoor)** that collects local climate data, and an **Indoor Dock** that displays live readings plus internet forecasts.

![System Architecture](https://img.shields.io/badge/Architecture-IoT%20Twin%20System-blueviolet)
![Platform](https://img.shields.io/badge/Platform-Raspberry%20Pi%20Pico%20W-red)
![Cloud](https://img.shields.io/badge/Cloud-ThingSpeak-success)

##  System Architecture

1.  **Outdoor Unit:** Reads sensors (Temp, Rain, Gas, Pressure) -> Uploads to **ThingSpeak**.
2.  **Indoor Unit:** Connects to Wi-Fi -> Downloads data from **ThingSpeak** + Forecasts from **Open-Meteo API** -> Displays on OLED screen.

---

##  UNIT A: Outdoor Terrace Station (The Sender)

Placed on the roof/terrace. Powered by a 5V adapter or battery.

###  Features
* **Real-time Sensing:** Temperature, Humidity, Rain, Air Quality, Pressure.
* **Edge Computing:** Calculates "Heat Index" (Feels Like) locally.
* **Safety:** Voltage divider protection for 5V sensors.
* **Cloud Sync:** Uploads data every 10 minutes.

###  Hardware Required
* Raspberry Pi Pico W
* DHT22 (Temp/Hum)
* MQ135 (Air Quality)
* BMP280 (Pressure)
* Rain Sensor Module (Digital)
* Resistors (10kΩ, 20kΩ)

###  Wiring & Pinout (Outdoor)

| Sensor | Sensor Pin | Pico Pin | Physical Pin | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **DHT22** | Data | **GP15** | Pin 20 | Temp/Hum |
| **Rain Sensor** | D0 (Digital) | **GP16** | Pin 21 | High=Dry, Low=Wet |
| **BMP280** | SDA | **GP0** | Pin 1 | I2C0 |
| | SCL | **GP1** | Pin 2 | I2C0 |
| **MQ135** | A0 (Analog) | **GP26** | Pin 31 | **⚠️ Use Voltage Divider** |
| **MQ135** | VCC | **VBUS** | Pin 40 | Needs 5V |

> **⚠️ Voltage Warning:** The MQ135 is a 5V device. Connect its A0 output to a voltage divider (20kΩ + 10kΩ) before connecting to Pico GP26 to avoid damaging the board.

---

##  UNIT B: Indoor Display Dock (The Receiver)

Placed on your desk/living room. Powered by USB.

###  Features
* **Live Dashboard:** Shows your Terrace Temp vs. API Forecast.
* **Smart Alerts:** Buzzer/LED beep if "Rain" status is received from the roof.
* **Visual Interface:** Uses an OLED (SSD1306) or LCD display.
* **Forecast Fetching:** Pulls "Today's Max/Min" from Open-Meteo.

###  Hardware Required
* Raspberry Pi Pico W
* 0.96" OLED Display (I2C SSD1306)
* Active Buzzer (Optional, for Rain Alert)
* LED (Optional, for Status)

###  Wiring & Pinout (Indoor)

| Component | Component Pin | Pico Pin | Physical Pin | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **OLED Display** | SDA | **GP0** | Pin 1 | I2C0 |
| | SCL | **GP1** | Pin 2 | I2C0 |
| | VCC | **3V3** | Pin 36 | Power |
| | GND | **GND** | Pin 38 | Ground |
| **Buzzer** | POS (+) | **GP15** | Pin 20 | Rain Alert |
| **Status LED** | Anode (+) | **GP14** | Pin 19 | Network Status |

---

##  Cloud & API Setup

### ThingSpeak (The Bridge)
Create a channel with these fields:
* **Field 1:** Temperature (Outdoor)
* **Field 2:** Humidity (Outdoor)
* **Field 3:** Pressure
* **Field 4:** Rain Status (0=Wet, 1=Dry)
* **Field 5:** Air Quality
* **Field 6:** Heat Index

### Open-Meteo (The Forecast)
The Indoor Unit queries this API for:
* Daily Max/Min Temp
* Sunrise/Sunset time

##  Installation Guide

### 1. Firmware
Flash both Pico W boards with the latest **MicroPython** firmware.

### 2. File Setup
**Outdoor Pico:**
* `main.py` (Sensor reading & Upload code)
* `secrets.py` (WiFi credentials)

**Indoor Pico:**
* `main.py` (Display logic & Download code)
* `ssd1306.py` (OLED Driver Library)
* `secrets.py` (WiFi credentials)

### 3. Configuration
Create `secrets.py` on **BOTH** units:
```python
SSID = "YOUR_WIFI_NAME"
PASSWORD = "YOUR_WIFI_PASSWORD"
