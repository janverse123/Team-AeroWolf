# 🤖 Team AeroWolf — ESP32 Robot Remote & Vision System

A remote robot control system, sensor telemetry, and live video streaming based on ESP32 and ESP32-CAM for the AeroWolf robot (garuda/team05/aerowolf). Features include temperature and humidity sensor readings, time stamping and daily data logging, automatic hotspot reporting to Firebase, real-time control via MQTT and WebSocket, and an FPV camera module (AeroWolf Cam).

---

## 📁 Repository Structure

- Index.html — An MQTT-over-WebSocket-based dashboard web interface (wss://broker. emqx.io:8084/mqtt) for controlling robot movement (F/B/L/R/S with a “hold-to-move” feature), adjusting motor speed, moving the arm and gripper servos (arm/grip/home), setting temperature cutoff limits, monitoring DHT21 and DS3231 telemetry, and viewing system logs in real time.
- Robot Program — Main ESP32 firmware that handles control of 2 DC motors (L298N), 2 arm and grip servos (ESP32Servo), DHT21 temperature and humidity readings, DS3231 RTC time and temperature with NTP synchronization (WIB / UTC+7), a non-blocking WiFiManager captive portal (esp32-aerowolf), MQTT communication (garuda/team05/aerowolf/...), daily CSV logging to a MicroSD card (SPI), and hotspot status reporting to the Firebase Realtime Database.
- Esp Cam Program — ESP32-CAM (AI-Thinker OV2640)-based real-time MJPEG video streaming firmware in Access Point mode (CAM-AERO / 192.168.4.1) with the AeroWolf Cam web interface on port 80 and video stream on port 81, featuring flashlight control (GPIO 4), 180-degree flip orientation, full-screen mode, and dynamic resolution settings (CIF, VGA, HD).

---

## ⚙️ Architecture & Key Features

- Motion Control & Servo Mechanisms: Controls the direction and speed of the DC motor via PWM (LEDC, 0–100%) as well as the movement of the arm servo (20°–160°, home position 30°) and the gripper servo (0°–180°, home position 30°) in 3° increments.
- MQTT Communication & Deadman Failsafe: Uses the EMQX broker (broker.emqx.io, TCP port 1883 on the ESP32 and SSL WebSocket port 8084 on the dashboard) with data, status (LWT online/offline), log, and ctrl topics, equipped with a deadman monitor (800 ms) that automatically stops the motor if motion commands are no longer received.
- Automatic Hotspot Detection & Mission Reporting: Detects when the DHT21 temperature reaches or exceeds 45.0 °C (HOTSPOT_TEMP) and sends the status {“hotspot”:true} to the Firebase Realtime Database (missions/team05.json) with an auto-retry mechanism every 500 ms until successfully sent.
- Temperature Protection (Thermal Trip) & MicroSD Data Logging: Activates the trip status and stops the motor when the temperature exceeds the cut-off limit (default 80.0 °C, automatically resets below the cut-off limit minus 5 °C), while simultaneously logging telemetry data to a daily CSV file (YYYYMMDD.csv) to a MicroSD card every 2000 ms with NTP and DS3231 RTC timestamps.
- Non-Blocking Network Configuration & Separate FPV: The Wi-Fi configuration portal (esp32-aerowolf) remains active in non-blocking mode so that hotspot settings can be changed at any time without interfering with sensor readings, while the ESP32-CAM video stream runs separately on the local AP network to maintain low latency.

## ⚒️ Hardware Components

- Microcontroller: ESP32 DevKit & ESP32-CAM (AI-Thinker OV2640)
- Actuators: L298N Motor Driver (IN1=26, IN2=27, ENA=32, IN3=14, IN4=25, ENB=33), 2x DC Geared Motors, 2x Servos (Arm on GPIO 17 & Gripper on GPIO 16)
- Sensors & Modules: DHT21 (GPIO 4), DS3231 RTC (SDA=21, SCL=22), MicroSD Module (CS=5, SCK=18, MISO=19, MOSI=23), Camera Flash LED (GPIO 4)

---

## 🚀 How to Run the System

1. **Upload Firmware to Microcontrollers:**
   - Open `Robot Program` in Arduino IDE / PlatformIO, install the required libraries (`WiFiManager`, `PubSubClient`, `ArduinoJson`, `ESP32Servo`, `DHT`, `RTClib`, and `SD`), and flash it to the **ESP32 DevKit**.
   - Open `Esp Cam Program`, select the **AI Thinker ESP32-CAM** board, and flash it to the **ESP32-CAM** module.

2. **Power Up & Configure Robot Wi-Fi (`WiFiManager`):**
   - Power on the robot and insert a formatted FAT32 MicroSD card into the MicroSD module.
   - Using a smartphone or laptop, connect to the ESP32 Access Point (`SSID: esp32-aerowolf`, `Password: aerowolf123`).
   - Open `http://192.168.4.1` in a browser, select **Configure WiFi**, and enter the active internet hotspot credentials so the ESP32 can connect to the EMQX MQTT broker, NTP server, and Firebase.

3. **Launch the Web Control Dashboard (`Index.html`):**
   - Ensure your control device (laptop or smartphone) is connected to the internet.
   - Open `Index.html` in any modern web browser and verify that the connection status indicator displays **ONLINE** (`garuda/team05/aerowolf`).
   - Use the directional buttons (`F/B/L/R/S`) with hold-to-move control, adjust PWM motor speed, operate the arm and gripper servos, set the thermal cut-off threshold, and monitor live telemetry and system logs.

4. **Connect to the FPV Camera Feed (`AeroWolf Cam`):**
   - On a dedicated viewing device (or secondary browser window), connect to the ESP32-CAM local Wi-Fi Access Point (`SSID: CAM-AERO`, `Password: aeroespcam`).
   - Open `http://192.168.4.1` in a web browser to view the live MJPEG stream (port 81) and adjust flashlight, 180° orientation flip, full-screen view, or video resolution (`CIF`, `VGA`, `HD`).
