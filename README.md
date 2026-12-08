# 🤖 Team AeroWolf — ESP32 Robot Remote & Vision System

Sistem kendali robot jarak jauh, telemetri sensor, dan live video streaming berbasis ESP32 dan ESP32-CAM untuk robot Team AeroWolf (garuda/team05/aerowolf). Dilengkapi pembacaan sensor suhu dan kelembapan, pencatatan waktu serta data log harian, pelaporan titik panas otomatis ke Firebase, kontrol real-time via MQTT WebSocket, dan modul kamera FPV (AeroWolf Cam).

---

## 📁 Struktur Repositori

- Index.html — Antarmuka web dashboard berbasis MQTT over WebSocket (wss://broker.emqx.io:8084/mqtt) untuk mengendalikan gerak robot (F/B/L/R/S dengan fitur hold-to-move), mengatur kecepatan motor, menggerakkan servo lengan dan capit (arm/grip/home), menetapkan batas cut-off suhu, memantau telemetri DHT21 dan DS3231, serta melihat log sistem secara real-time.
- Program Robot — Firmware utama ESP32 yang menangani kendali 2 motor DC (L298N), 2 servo lengan dan capit (ESP32Servo), pembacaan suhu dan kelembapan DHT21, waktu dan suhu RTC DS3231 dengan sinkronisasi NTP (WIB / UTC+7), captive portal WiFiManager non-blocking (esp32-aerowolf), komunikasi MQTT (garuda/team05/aerowolf/...), pencatatan log CSV harian ke MicroSD (SPI), serta pelaporan status hotspot ke Firebase Realtime Database.
- Program Esp cam — Firmware streaming video MJPEG real-time berbasis ESP32-CAM (AI-Thinker OV2640) dalam mode Access Point (CAM-AERO / 192.168.4.1) dengan antarmuka web AeroWolf Cam pada port 80 dan stream video pada port 81, dilengkapi kontrol lampu flash (GPIO 4), orientasi flip 180 derajat, mode fullscreen, serta pengaturan resolusi dinamis (CIF, VGA, HD).

---

## ⚙️ Arsitektur & Fitur Utama

- Kontrol Gerak & Mekanisme Servo: Mengatur arah dan kecepatan motor DC via PWM (LEDC, 0–100%) serta pergerakan servo lengan (20°–160°, posisi home 30°) dan servo capit (0°–180°, posisi home 30°) dengan step 3°.
- Komunikasi MQTT & Failsafe Deadman: Menggunakan broker EMQX (broker.emqx.io, TCP port 1883 pada ESP32 dan WebSocket SSL port 8084 pada dashboard) dengan topik data, status (LWT online/offline), log, dan ctrl, dilengkapi pengawas deadman (800 ms) yang otomatis menghentikan motor jika perintah gerak tidak lagi diterima.
- Hotspot Otomatis & Pelaporan Misi: Mendeteksi suhu DHT21 mencapai atau melebihi 45.0 °C (HOTSPOT_TEMP) dan mengirimkan status {"hotspot":true} ke Firebase Realtime Database (missions/team05.json) dengan mekanisme auto-retry setiap 500 ms hingga berhasil terkirim.
- Proteksi Suhu (Thermal Trip) & Data Logging MicroSD: Mengaktifkan status trip dan menghentikan motor saat suhu melampaui batas cut (default 80.0 °C, reset otomatis di bawah cut - 5 °C), sekaligus mencatat data telemetri ke berkas CSV harian (YYYYMMDD.csv) pada kartu MicroSD setiap 2000 ms dengan stempel waktu NTP dan RTC DS3231.
- Konfigurasi Jaringan Non-Blocking & FPV Terpisah: Portal konfigurasi Wi-Fi (esp32-aerowolf) tetap aktif secara non-blocking agar pengaturan hotspot dapat diubah kapan saja tanpa mengganggu pembacaan sensor, sementara jalur video ESP32-CAM berjalan terpisah pada jaringan AP lokal demi menjaga latensi tetap rendah.

## 🛠️ Komponen Perangkat Keras

- Mikrokontroler: ESP32 DevKit & ESP32-CAM (AI-Thinker OV2640)
- Aktuator: Driver Motor L298N (IN1=26, IN2=27, ENA=32, IN3=14, IN4=25, ENB=33), 2x Motor DC Gearbox, 2x Servo (Lengan GPIO 17 & Capit GPIO 16)
- Sensor & Modul: DHT21 (GPIO 4), RTC DS3231 (SDA=21, SCL=22), Modul MicroSD (CS=5, SCK=18, MISO=19, MOSI=23), LED Flash Kamera (GPIO 4)
