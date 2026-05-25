# SmartGarden IoT — Lộ Trình Xây Dựng Chi Tiết

## Context

Dự án SmartGarden là hệ thống vườn thông minh IoT: ESP32 đọc cảm biến (độ ẩm đất, nhiệt độ, ánh sáng, mực nước), gửi MQTT lên server tự deploy, hiển thị Web + Mobile App. Deadline 2-4 tuần. Chưa có phần cứng. Được tự chọn công nghệ.

**Stack chọn:**

- Firmware: ESP32 + Arduino C++ (MQTT client)
- Broker: **Mosquitto (tự host trên Raspberry Pi / máy tính local)**
- Backend: Node.js (MQTT subscriber + REST API + WebSocket) — cùng server với Mosquitto
- Database: SQLite (đơn giản, đủ dùng)
- Web Dashboard: React + TailwindCSS + Vite
- Mobile App: Flutter
- Remote access: **bore.pub** (hoặc ngrok) — public URL cho MQTT + Web

---

## PHASE 0 — Chuẩn Bị (Ngày 1-2)

### 0.1 Mua linh kiện

| STT | Linh kiện                           | Số lượng | Ước tính giá | Ghi chú                         |
| --- | ----------------------------------- | -------- | ------------ | ------------------------------- |
| 1   | ESP32 DevKit V1                     | 1        | 80-120K      | Hoặc ESP32 S3 (wifi mạnh hơn)   |
| 2   | Cảm biến độ ẩm đất Capacitive v2    | 2        | 40-60K       | Tốt hơn loại điện trở, bền hơn  |
| 3   | DHT22 (nhiệt độ + độ ẩm không khí)  | 1        | 30-50K       | Hoặc BME280 (chính xác hơn)     |
| 4   | Cảm biến ánh sáng BH1750            | 1        | 25-40K       | I2C, đo lux chính xác           |
| 5   | Cảm biến mực nước (siêu âm HC-SR04) | 1        | 25-40K       | Hoặc cảm biến mực nước dạng que |
| 6   | Relay module 1 kênh (5V)            | 2        | 20-30K       | Điều khiển bơm                  |
| 7   | Máy bơm nước mini 5V/12V            | 1        | 30-50K       | Loại nhỏ cho bể/chậu            |
| 8   | Nguồn adapter 5V-3A                 | 1        | 40-60K       | Nuôi ESP32 + relay              |
| 9   | Dây nối (Jumper wire)               | 1 bộ     | 20-30K       | Male-female, female-female      |
| 10  | Breadboard                          | 1        | 20-30K       | 830 điểm                        |
| 11  | Điện trở (220Ω, 10KΩ)               | vài cái  | 5K           | Bảo vệ LED, divider voltage     |
| 12  | Water tank / bình nước              | 1        | tuỳ          | Tận dụng vật có sẵn             |

**Mua online:** Shopee/Tiki/Lazada. Tổng ước tính: **300-500K VND**.

### 0.2 Cài đặt môi trường

````bash
# 1. Arduino IDE + ESP32 board
- Tải Arduino IDE: https://arduino.cc
- Thêm ESP32 board: File → Preferences → Additional boards URLs
  https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
- Tools → Board → ESP32 Dev Module
- Install library: PubSubClient (MQTT), DHT, BH1750

# 2. VS Code + PlatformIO (thay thế Arduino IDE)
- Tải VS Code
- Cài PlatformIO extension
- Tạo project: PlatformIO Home → New Project → ESP32 DevKitC

# 3. Node.js 20 LTS
node --version  # confirm

# 4. Flutter SDK (cho mobile app)
flutter --version  # confirm

# 5. Mosquitto MQTT Broker (tự host)
## Cách 1: Trên Raspberry Pi (khuyên dùng — tiết kiệm điện, chạy 24/7)
```bash
# Cài Mosquitto trên Raspberry Pi OS
sudo apt update && sudo apt install -y mosquitto mosquitto-clients
sudo systemctl enable mosquitto
sudo systemctl start mosquitto

# Bật WebSocket (cần cho web dashboard)
# Edit: sudo nano /etc/mosquitto/mosquitto.conf
# Thêm:
#   port 1883
#   listener 9001
#   protocol websockets
#   allow_anonymous true
sudo systemctl restart mosquitto
````

## Cách 2: Trên máy tính Windows (dev/test)

```bash
# Tải: https://mosquitto.org/download/
# Chạy: mosquitto -v -p 1883
# -v = verbose (xem log)
```

## Cách 3: Trên máy Linux (Ubuntu/WSL)

```bash
sudo apt install -y mosquitto mosquitto-clients
sudo systemctl enable mosquitto
sudo systemctl start mosquitto
```

## Remote access (truy cập từ xa, không cần public IP)

### Option A: bore.pub (đơn giản nhất, miễn phí)

```bash
# Cài bore: cargo install bore-cli  (hoặc tải binary)
bore local 1883 --to bore.pub
# Output: tcp://...bore.pub:...  ← dùng URL này cho ESP32/backend
```

### Option B: ngrok (nhiều tính năng hơn)

```bash
# Tải ngrok, đăng ký free account
ngrok tcp 1883
# Output: tcp://...ngrok.io:...  ← dùng cho ESP32/backend
```

> **Lưu ý:** bore.pub có thể thay đổi port mỗi lần restart. Nếu cần stable URL, dùng ngrok (free account cho 1 tunnel) hoặc deploy lên VPS (DigitalOcean/Railway droplet).

# 6. Git

git --version
git init

```

### 0.3 Cấu trúc thư mục dự án

```

d:/20252/IOT/Project/
├── firmware/ # Code ESP32 (Arduino/PlatformIO)
├── backend/ # Node.js server
├── web-dashboard/ # React web app
├── mobile-app/ # Flutter mobile app
├── docs/ # Tài liệu, sơ đồ
└── README.md

```

---

## PHASE 1 — ESP32 Firmware (Ngày 3-6)

**Mục tiêu:** ESP32 đọc cảm biến → gửi MQTT thành công

### 1.1 ESP32 kết nối WiFi
- [ ] Kết nối WiFi với retry logic
- [ ] In ra Serial Monitor: IP, WiFi status
- [ ] Watchdog timer reset nếu mất kết nối

### 1.2 Đọc từng cảm biến (test riêng lẻ)

**Độ ẩm đất Capacitive:**
```

Chân: VCC(GND/5V) → A0 (GPIO36/VP)
→ Giá trị: 0-4095 (ADC 12-bit)
→ 0 = ngập nước, 4095 = khô kiệt
→ Quy đổi %: map(value, dry_value, wet_value, 0, 100)

```

**DHT22:**
```

Chân: DATA → GPIO4, VCC → 3.3V, GND
→ Thư viện: DHT sensor library
→ Giá trị: temperature (°C), humidity (%)

```

**BH1750 (I2C):**
```

Chân: SDA→GPIO21, SCL→GPIO22, ADD→GND
→ Thư viện: BH1750
→ Giá trị: lux (0-65535)

```

**HC-SR04 (mực nước):**
```

Chân: TRIG→GPIO5, ECHO→GPIO18
→ Khoảng cách: 2cm - 400cm
→ Tính % đầy: (1 - distance/max_distance) \* 100

````

### 1.3 Gửi MQTT

```cpp
// Topic structure:
smartgarden/{device_id}/sensors     // gửi dữ liệu cảm biến
smartgarden/{device_id}/actuators   // nhận lệnh bật/tắt bơm
smartgarden/{device_id}/status      // heartbeat/online status

// MQTT Config — tự host Mosquitto
#define MQTT_BROKER    "bore.pub"   // hoặc IP local: "192.168.1.x"
// Nếu dùng bore/ngrok tunnel:
#define MQTT_BROKER    "tcp://...bore.pub:PORT_NUMBER"
#define MQTT_PORT       1883
#define MQTT_USER       ""           // mosquitto mặc định: anonymous
#define MQTT_PASSWORD   ""
````

```cpp
// Payload JSON:
{
  "device_id": "sg-001",
  "timestamp": 1716200000,
  "soil_moisture": 45.2,      // %
  "temperature": 28.5,        // °C
  "humidity": 72.0,           // %
  "light": 12500,             // lux
  "water_level": 85.0,        // %
  "pump_status": false        // bơm đang bật/tắt
}
```

### 1.4 Điều khiển bơm qua Relay

```cpp
// Relay: IN → GPIO26
// LOW = bật bơm, HIGH = tắt bơm (tùy module relay)
digitalWrite(RELAY_PIN, LOW);  // bật bơm
digitalWrite(RELAY_PIN, HIGH); // tắt bơm
```

### 1.5 Logic tự động (trên ESP32 hoặc backend)

```
Độ ẩm đất < 30% → Bật bơm 10 giây → Tắt bơm
Độ ẩm đất > 60% → Không bơm
Mực nước < 15%  → Cảnh báo, không bơm
```

### 1.6 Cấu trúc firmware

```
firmware/
├── src/
│   ├── main.cpp              # Entry point, loop chính
│   ├── config.h              # WiFi, MQTT, thresholds
│   ├── sensors/
│   │   ├── SoilSensor.h/.cpp
│   │   ├── DHT22Sensor.h/.cpp
│   │   ├── LightSensor.h/.cpp
│   │   └── WaterLevelSensor.h/.cpp
│   ├── communication/
│   │   ├── WiFiManager.h/.cpp
│   │   └── MQTTClient.h/.cpp
│   └── actuator/
│       └── PumpController.h/.cpp
├── platformio.ini
└── lib/                      # External libraries
```

**Firmware file chính cần tạo:**

- `firmware/src/main.cpp`
- `firmware/src/config.h`
- `firmware/src/sensors/*.h` + `*.cpp`
- `firmware/src/communication/WiFiManager.h` + `WiFiManager.cpp`
- `firmware/src/communication/MQTTClient.h` + `MQTTClient.cpp`
- `firmware/src/actuator/PumpController.h` + `PumpController.cpp`
- `firmware/platformio.ini`

---

## PHASE 2 — Backend Server (Ngày 7-10)

**Mục tiêu:** Backend nhận MQTT → lưu SQLite → cung cấp REST API + WebSocket

### 2.1 Node.js Server setup

```bash
cd backend
npm init -y
npm install express mqtt sqlite3 cors ws dotenv node-cron
npm install -D nodemon
```

### 2.2 MQTT Subscriber → Database

```javascript
// Kết nối Mosquitto tự host
// Local: mqtt://localhost:1883
// Remote (bore/ngrok): mqtt://bore.pub:PORT
const mqtt = require("mqtt");
const client = mqtt.connect("mqtt://localhost:1883", {
  // Nếu mosquitto có auth:
  // username: 'your_user',
  // password: 'your_pass'
});

client.on("message", (topic, message) => {
  // topic: smartgarden/sg-001/sensors
  // Insert vào SQLite + gửi WebSocket
});
```

### 2.3 SQLite Schema

```sql
-- Bảng sensor data
CREATE TABLE sensor_logs (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  device_id TEXT NOT NULL,
  timestamp INTEGER NOT NULL,
  soil_moisture REAL,
  temperature REAL,
  humidity REAL,
  light INTEGER,
  water_level REAL,
  pump_status INTEGER,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

-- Bảng device
CREATE TABLE devices (
  id TEXT PRIMARY KEY,
  name TEXT,
  location TEXT,
  online INTEGER DEFAULT 0,
  last_seen INTEGER
);

-- Bảng settings/thresholds
CREATE TABLE thresholds (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  device_id TEXT,
  soil_moisture_min INTEGER DEFAULT 30,
  soil_moisture_max INTEGER DEFAULT 60,
  water_level_min INTEGER DEFAULT 15,
  temperature_max INTEGER DEFAULT 40,
  pump_duration_sec INTEGER DEFAULT 10
);

-- Bảng alerts
CREATE TABLE alerts (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  device_id TEXT,
  type TEXT,
  message TEXT,
  timestamp INTEGER,
  acknowledged INTEGER DEFAULT 0
);

-- Bảng pump history
CREATE TABLE pump_history (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  device_id TEXT,
  action TEXT,  -- 'ON' or 'OFF'
  trigger TEXT, -- 'AUTO' or 'MANUAL'
  timestamp INTEGER
);
```

### 2.4 REST API Endpoints

```
GET  /api/sensors/latest/:deviceId          → Dữ liệu mới nhất
GET  /api/sensors/history/:deviceId        → Lịch sử (query: from, to, limit)
GET  /api/sensors/history/:deviceId/hourly → Trung bình theo giờ
GET  /api/alerts/:deviceId                 → Danh sách cảnh báo
POST /api/alerts/:alertId/acknowledge      → Đánh dấu đã đọc
POST /api/pump/:deviceId/control           → Bật/tắt bơm thủ công
GET  /api/pump/history/:deviceId           → Lịch sử bơm
GET  /api/settings/:deviceId               → Lấy ngưỡng
PUT  /api/settings/:deviceId               → Cập nhật ngưỡng
GET  /api/device/:deviceId                 → Thông tin device
POST /api/device/register                  → Đăng ký device mới
```

### 2.5 WebSocket (Real-time)

```javascript
// Khi backend nhận MQTT → forward WebSocket cho dashboard
wss.clients.forEach((client) => {
  if (client.readyState === WebSocket.OPEN) {
    client.send(JSON.stringify(data));
  }
});
```

### 2.6 Alert Engine

```
MQTT data →
  Check soil_moisture < threshold.min → CREATE ALERT "Đất khô"
  Check water_level < threshold → CREATE ALERT "Thiếu nước"
  Check temperature > threshold → CREATE ALERT "Nhiệt độ cao"
  Insert alert → POST /api/alerts/:deviceId (hoặc notify qua Telegram)
```

### 2.7 Cấu trúc backend

```
backend/
├── src/
│   ├── index.js              # Entry point
│   ├── config/
│   │   └── index.js          # env variables
│   ├── db/
│   │   ├── database.js       # SQLite connection
│   │   └── schema.sql        # DB schema
│   ├── mqtt/
│   │   └── subscriber.js     # MQTT client → DB
│   ├── routes/
│   │   ├── sensors.js
│   │   ├── alerts.js
│   │   ├── pump.js
│   │   ├── settings.js
│   │   └── devices.js
│   ├── services/
│   │   ├── alertEngine.js    # Rule check → create alerts
│   │   └── mqttPublisher.js # Pub lệnh xuống ESP32
│   └── websocket/
│       └── handler.js        # WS broadcast
├── data/                     # SQLite .db file
├── .env
├── package.json
└── .gitignore
```

**Backend files cần tạo:**

- `backend/src/index.js`
- `backend/src/config/index.js`
- `backend/src/db/database.js`
- `backend/src/db/schema.sql`
- `backend/src/mqtt/subscriber.js`
- `backend/src/routes/sensors.js`
- `backend/src/routes/alerts.js`
- `backend/src/routes/pump.js`
- `backend/src/routes/settings.js`
- `backend/src/routes/devices.js`
- `backend/src/services/alertEngine.js`
- `backend/src/services/mqttPublisher.js`
- `backend/src/websocket/handler.js`
- `backend/.env`
- `backend/package.json`

---

## PHASE 3 — Web Dashboard (Ngày 11-15)

**Mục tiêu:** React dashboard hiển thị real-time data + điều khiển

### 3.1 Setup React + Vite + TailwindCSS

```bash
cd web-dashboard
npm create vite@latest . -- --template react
npm install tailwindcss postcss autoprefixer
npx tailwindcss init -p
npm install axios recharts react-router-dom lucide-react
```

### 3.2 Trang chính: Dashboard Overview

```
┌──────────────────────────────────────────────────────┐
│ 🌱 SmartGarden Dashboard        [Device: SG-001] [⚙] │
├──────────┬──────────┬──────────┬──────────┬─────────┤
│ 💧 Soil  │ 🌡 Temp  │ 💨 Humid │ ☀️ Light  │ 🌊 Water│
│   45%    │  28.5°C  │   72%    │  12500lux│   85%   │
│ ● Good   │ ● Good   │ ● Good   │ ● Good   │ ● Good  │
└──────────┴──────────┴──────────┴──────────┴─────────┘

┌─── Biểu đồ (Recharts) ────────────────────────────────┐
│ 📈 Soil Moisture (24h)                                │
│ [Line chart - 1 ngày / 7 ngày / 30 ngày]              │
└───────────────────────────────────────────────────────┘

┌─── Pump Control ─────┐ ┌─── Alerts ───────────────────┐
│ 🔌 Pump: [OFF]       │ │ ⚠ Thiếu nước - 10:30      │
│ [ON] [AUTO] [OFF]    │ │ ⚠ Đất khô - 14:15         │
│ Duration: [10] sec   │ │ ✓ Tất cả bình thường       │
└──────────────────────┘ └─────────────────────────────┘
```

### 3.3 Trang History

- Biểu đồ đường (Recharts LineChart) — chọn khoảng thời gian
- Toggle hiển thị từng sensor
- Export CSV

### 3.4 Trang Settings

- Cài ngưỡng (slider): độ ẩm đất min/max, thời gian bơm
- Cài đặt device (tên, vị trí)
- Cấu hình WiFi (SSID/password) → gửi xuống ESP32

### 3.5 Web App structure

```
web-dashboard/
├── src/
│   ├── main.jsx
│   ├── App.jsx
│   ├── pages/
│   │   ├── Dashboard.jsx     # Trang chính
│   │   ├── History.jsx       # Biểu đồ lịch sử
│   │   ├── Alerts.jsx        # Trang cảnh báo
│   │   ├── Settings.jsx      # Cài đặt ngưỡng
│   │   └── Control.jsx       # Điều khiển thủ công
│   ├── components/
│   │   ├── SensorCard.jsx    # Card hiển thị 1 sensor
│   │   ├── ChartPanel.jsx    # Recharts line chart
│   │   ├── PumpControl.jsx   # Nút bật/tắt bơm
│   │   ├── AlertList.jsx     # Danh sách cảnh báo
│   │   ├── ThresholdSlider.jsx
│   │   └── Layout.jsx        # Header, sidebar
│   ├── hooks/
│   │   ├── useWebSocket.js   # WS connection
│   │   ├── useSensorData.js  # Fetch API data
│   │   └── useAlerts.js
│   ├── services/
│   │   └── api.js            # Axios instance
│   └── index.css
├── tailwind.config.js
├── vite.config.js
└── package.json
```

**Web dashboard files cần tạo:**

- `web-dashboard/src/App.jsx`
- `web-dashboard/src/pages/Dashboard.jsx`
- `web-dashboard/src/pages/History.jsx`
- `web-dashboard/src/pages/Alerts.jsx`
- `web-dashboard/src/pages/Settings.jsx`
- `web-dashboard/src/pages/Control.jsx`
- `web-dashboard/src/components/SensorCard.jsx`
- `web-dashboard/src/components/ChartPanel.jsx`
- `web-dashboard/src/components/PumpControl.jsx`
- `web-dashboard/src/components/AlertList.jsx`
- `web-dashboard/src/components/Layout.jsx`
- `web-dashboard/src/hooks/useWebSocket.js`
- `web-dashboard/src/hooks/useSensorData.js`
- `web-dashboard/src/services/api.js`
- `web-dashboard/tailwind.config.js`
- `web-dashboard/vite.config.js`

---

## PHASE 4 — Mobile App (Ngày 16-21)

**Mục tiêu:** Flutter app cho Android/iOS

### 4.1 Setup Flutter

```bash
flutter create smartgarden_app
cd smartgarden_app
flutter pub add mqtt_client provider http web_socket_channel
flutter pub add flutter_local_notifications
```

### 4.2 Cấu trúc App

```
lib/
├── main.dart
├── app.dart
├── config/
│   ├── api_config.dart
│   └── constants.dart
├── models/
│   ├── sensor_data.dart
│   ├── device.dart
│   ├── alert.dart
│   └── settings.dart
├── services/
│   ├── mqtt_service.dart    # MQTT real-time
│   ├── api_service.dart     # REST API calls
│   └── notification_service.dart
├── providers/
│   ├── sensor_provider.dart
│   ├── alert_provider.dart
│   ├── pump_provider.dart
│   └── settings_provider.dart
├── screens/
│   ├── home_screen.dart     # Dashboard chính
│   ├── history_screen.dart  # Biểu đồ lịch sử
│   ├── alerts_screen.dart    # Cảnh báo
│   ├── control_screen.dart   # Điều khiển bơm
│   └── settings_screen.dart  # Cài đặt
└── widgets/
    ├── sensor_card.dart
    ├── mini_chart.dart
    ├── pump_toggle.dart
    ├── alert_item.dart
    └── status_indicator.dart
```

### 4.3 Màn hình chính (Home)

```
┌────────────────────────┐
│ 🌱 SmartGarden          │
├────────────────────────┤
│ ● Online | SG-001      │
├────────────────────────┤
│ [Sensor cards grid]    │
│ ┌──────┐ ┌──────┐     │
│ │  💧  │ │ 🌡   │     │
│ │ 45%  │ │28.5°C│     │
│ │ Soil │ │ Temp │     │
│ └──────┘ └──────┘     │
│ ┌──────┐ ┌──────┐     │
│ │ 💨   │ │ ☀️   │     │
│ │ 72%  │ │12500 │     │
│ │Humid │ │ Lux  │     │
│ └──────┘ └──────┘     │
├────────────────────────┤
│ 🔌 Bơm: [OFF]          │
│ [Bật] [Tắt] [Auto]    │
├────────────────────────┤
│ ⚠ Alerts (2)          │
│ - Thiếu nước          │
│ - Đất khô             │
├────────────────────────┤
│ [Home] [History] [⚙]  │
└────────────────────────┘
```

### 4.4 Push Notifications

- Dùng `flutter_local_notifications`
- Thông báo khi: đất quá khô, thiếu nước, nhiệt độ bất thường
- Thông báo khi bơm bật/tắt

---

## PHASE 5 — Tích Hợp & Kiểm Thử (Ngày 22-26)

### 5.1 Tích hợp toàn hệ thống

```
ESP32 → MQTT (HiveMQ) → Backend (Node.js) → SQLite
                                    ↓
                            WebSocket → Web Dashboard
                                    ↓
                            REST API → Flutter App
```

### 5.2 Test cases

| STT | Test                    | Kỳ vọng                        |
| --- | ----------------------- | ------------------------------ |
| 1   | ESP32 gửi data lên MQTT | Payload đúng format, 5-10s/lần |
| 2   | Backend nhận + lưu DB   | Data xuất hiện trong SQLite    |
| 3   | Web dashboard real-time | Card cập nhật < 2s             |
| 4   | Biểu đồ lịch sử         | Hiển thị 7 ngày gần nhất       |
| 5   | Bật bơm từ Web          | Relay đóng, bơm chạy           |
| 6   | Bật bơm từ Mobile       | Relay đóng, bơm chạy           |
| 7   | Tự động bơm khi đất khô | ESP32 tự bật bơm               |
| 8   | Cảnh báo khi thiếu nước | Alert hiển thị trên dashboard  |
| 9   | ESP32 reconnect WiFi    | Tự kết nối lại sau 30s         |
| 10  | Ngưỡng cài đặt          | Bơm chạy theo ngưỡng mới       |

---

## PHASE 6 — Hoàn Thiện (Ngày 27-28)

### 6.1 Tài liệu

- [ ] README.md (tổng quan, cách cài đặt, cách chạy)
- [ ] Sơ đồ kiến trúc (dùng draw.io hoặc Excalidraw)
- [ ] Sơ đồ mạch điện (Fritzing)
- [ ] Video demo (2-5 phút)

### 6.2 Deployment

```
Backend:    Railway / Render (free tier)
Web:        Vercel / Netlify (free)
HiveMQ:     Cloud free tier
APK:        flutter build apk → chia sẻ file
```

---

## Tổng Kết Timeline

```
Tuần 1 (Ngày 1-7):   Phase 0 + Phase 1 (mua hàng, setup, ESP32 firmware)
Tuần 2 (Ngày 8-14):  Phase 2 + Phase 3 (backend + web dashboard)
Tuần 3 (Ngày 15-21): Phase 3 (hoàn thiện) + Phase 4 (mobile app)
Tuần 4 (Ngày 22-28): Phase 5 + Phase 6 (test, tích hợp, docs, demo)
```

## Chi Phí Ước Tính

| Hạng mục                                    | Chi phí                                                |
| ------------------------------------------- | ------------------------------------------------------ |
| Linh kiện phần cứng                         | 300-500K VND                                           |
| Mosquitto (tự host, Raspberry Pi)           | ~700K (nếu mua RPi mới) hoặc 0K (dùng máy tính có sẵn) |
| bore.pub tunnel                             | Miễn phí                                               |
| Backend hosting (cùng server với Mosquitto) | Miễn phí                                               |
| Web hosting (Vercel)                        | Miễn phí                                               |
| **Tổng**                                    | **~400K - 1.2M VND**                                   |

## Lưu Ý Quan Trọng: Remote Access

Khi ESP32 không cùng mạng LAN với server, cần tunnel để truy cập từ xa:

```
[ESP32] --WiFi--> [bore/ngrok tunnel] --> [Mosquitto Server]
```

**Khuyên dùng cho production:**

- Mua VPS rẻ (DigitalOcean / Oracle Free Tier / Railway) → cài Mosquitto + Backend
- Cài đặt domain free: duckdns.org + Cloudflare
- Lúc này ESP32 kết nối trực tiếp đến VPS IP, không cần tunnel

```
[ESP32] --> [VPS: Mosquitto + Backend] --> [Web Dashboard (Vercel)]
```
