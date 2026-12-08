Team AeroWolf — ESP32 Robot Remote & Vision System
Sistem kendali robot jarak jauh berbasis ESP32 dengan telemetri sensor suhu/kelembapan, pencatatan waktu & data log, notifikasi batas suhu ke Firebase, kontrol real-time via MQTT WebSocket, serta modul kamera ESP32-CAM (AeroWolf Cam).

📁 Struktur Repositori

-Index.html — Antarmuka web dashboard untuk mengendalikan gerak robot (F/B/L/R/S), mengatur kecepatan motor, menggerakkan servo lengan & capit (arm/grip/home), menetapkan batas cut-off suhu, memantau telemetri DHT21 & DS3231, serta melihat log sistem secara real-time via MQTT WebSocket (wss://broker.emqx.io:8084/mqtt).

-Program Robot — Firmware utama ESP32 yang menangani kendali motor DC (L298N), servo lengan & capit (ESP32Servo), pembacaan suhu & kelembapan DHT21, waktu & suhu RTC DS3231 dengan sinkronisasi NTP (WIB / UTC+7), captive portal WiFiManager (esp32-aerowolf), komunikasi MQTT (garuda/team05/aerowolf/...), pencatatan log .csv ke MicroSD (SPI), serta pelaporan status hotspot ke Firebase Realtime Database.

-Program Esp cam — Firmware streaming video real-time berbasis ESP32-CAM (AI-Thinker OV2640) dengan mode Access Point (CAM-AERO / 192.168.4.1), kontrol lampu flash (GPIO 4), orientasi flip 180 derajat, mode fullscreen, serta pengaturan resolusi (CIF, VGA, HD) pada port 80 (Web UI) dan 81 (MJPEG stream).

⚙️ Arsitektur & Fitur Utama

-Kontrol Gerak & Mekanisme Servo: Mengatur arah dan kecepatan motor DC via PWM (LEDC, 0–100%) serta pergerakan servo lengan (20°–160°, home 30°) dan servo capit (0°–180°, home 30°) dengan step 3°.

-Komunikasi MQTT & Failsafe Deadman: Menggunakan broker EMQX (broker.emqx.io) dengan topik data, status (LWT online/offline), log, dan ctrl, dilengkapi pengawas deadman (800 ms) yang otomatis menghentikan motor jika perintah gerak tidak diterima.

-Hotspot Otomatis & Pelaporan Misi: Mendeteksi suhu DHT21 mencapai atau melebihi 45.0 °C (HOTSPOT_TEMP) dan mengirimkan {"hotspot":true} ke Firebase Realtime Database (missions/team05.json) dengan mekanisme retry (500 ms).

-Proteksi Suhu (Thermal Trip) & Data Logging MicroSD: Mengaktifkan status trip dan menghentikan motor saat suhu melampaui batas cut (default 80.0 °C, reset di bawah cut - 5 °C), sekaligus mencatat data telemetri ke berkas CSV harian (YYYYMMDD.csv) pada kartu MicroSD tiap 2000 ms.

🛠️ Komponen Perangkat Keras

-Mikrokontroler: ESP32 DevKit & ESP32-CAM (AI-Thinker OV2640)

-Aktuator: Driver Motor L298N (IN1=26, IN2=27, ENA=32, IN3=14, IN4=25, ENB=33), 2x Motor DC, 2x Servo (Lengan GPIO 17 & Capit GPIO 16)

-Sensor & Modul: DHT21 (GPIO 4), RTC DS3231 (SDA=21, SCL=22), Modul MicroSD (CS=5, SCK=18, MISO=19, MOSI=23), LED Flash Kamera (GPIO 4)
