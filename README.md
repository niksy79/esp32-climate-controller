# Smart Refrigerated Display Case Controler

**ESP32-S3 · Nextion Touchscreen · WiFi Web Interface**

> ⚠️ This is a portfolio showcase. Source code is proprietary and not publicly available.

A professional-grade smart controller for refrigerated display cases, built around the ESP32-S3 microcontroller. The system manages temperature, humidity, ventilation, and lighting in real time, with support for multiple predefined operating modes. Control is available via a Nextion touchscreen display and remotely through a WiFi web interface.

---

## Key Features

| Feature | Description |
|---|---|
| **ESP32-S3** | Dual-core microcontroller @ 240 MHz |
| **Nextion Display** | 3.5" color touchscreen, 320×240px |
| **WiFi Web Interface** | Browser-based access — no app required |
| **Logging & History** | Cycle analytics and sensor data charts |

---

## Operating Modes

The system supports **six operating modes**, selectable directly from the touchscreen. Each mode is optimized for a specific product type or storage condition.

| Mode | Description |
|---|---|
| **Dryer (Standard)** | Standard cooling — activates when ambient temperature exceeds the set point |
| **Dryer (Heating)** | Priority heating to maintain temperature above ambient |
| **Room Temperature** | Fixed 21°C ±1°C — heating and cooling for fermentation and activation |
| **Beer & Beverages** | Precise low-temperature maintenance, fixed 6.5°C ±1°C |
| **Meat Aging** | Optimal climate for the dry-aging process |
| **Refrigerator** | Sub-modes: Meat/Fish 1.5°C · Dairy 3.5°C · Prepared Foods 5.5°C · Produce 9°C |

### Adaptive Climate Control

The system automatically adapts to changing ambient conditions. If the external temperature drops below the target set point, the controller switches to heating mode to force the compressor into cycle and maintain proper dehumidification. When conditions normalize and compressor cycles become self-sustaining again, the system reverts to standard mode automatically — no user intervention required.

---

## Touchscreen Interface

### Main Screen

<img src="docs/images/control-panel/start-screen.png" width="400">

*Real-time temperature, humidity, time and error indicator*

### Mode Selection

<img src="docs/images/control-panel/modes.png" width="400"> <img src="docs/images/control-panel/mode-fridge.png" width="400">

*Mode menu (left) · Refrigerator sub-modes (right)*

### Settings Menu

All configurable parameters are accessible from the touchscreen, organized into logical groups:

<img src="docs/images/control-panel/temp-humidity-settings.png" width="400"> <img src="docs/images/control-panel/fan-settings.png" width="400">

*Temperature & humidity thresholds (left) · Fan duty cycle configuration (right)*

<img src="docs/images/control-panel/display-settings.png" width="400"> <img src="docs/images/control-panel/wifi-settings.png" width="400">

*Display brightness and sleep timeout (left) · WiFi configuration (right)*

- **Temperature & Humidity** — Target values and hysteresis thresholds
- **Fan** — PWM speed control with configurable on/off duty cycles
- **Display** — Brightness, sleep timeout, and lighting mode
- **WiFi** — Network connection and configuration reset

The PIR motion sensor enables an automatic mode: when motion is detected near the unit, the display and internal lighting activate automatically.

<img src="docs/images/control-panel/monitoring-on.png" width="400">

*Live monitoring view — all component states visible at a glance*

---

## WiFi Web Interface

The controller runs its own web server and can operate fully **offline** — WiFi connectivity is optional. When connected to a local network, the web interface is accessible from any browser. No app installation is required.

### Monitoring

<img src="docs/images/wifi-pages/monitoring.png" width="600">

*Home page — real-time temperature, humidity, component status and system info*

Real-time readouts of temperature and humidity, status of all controlled components (compressor, heater, dehumidifier, fan), active operating mode, system uptime, free memory, and fan speed.

### Settings & Mode Selection

<img src="docs/images/wifi-pages/settings.png" width="600">

*Full mode configuration and parameter control from the browser*

Full configuration of operating modes via the browser. Each mode shows its target temperature and activation conditions. All touchscreen modes are available here as well.

### History & Analytics

<img src="docs/images/wifi-pages/compr-cycles.png" width="600">

*Compressor cycle statistics — count, average on/off durations, humidity delta per cycle*

<img src="docs/images/wifi-pages/history.png" width="600">

*Interactive T/RH chart with Day · Week · Month · All filters*

Compressor cycle data is key for evaluating climate efficiency and fine-tuning settings — adjusting temperature targets or toggling supplemental heating to optimize cycle frequency and dehumidification performance.

### System Logs & OTA Update

<img src="docs/images/wifi-pages/logs.png" width="600"> <img src="docs/images/wifi-pages/update.png" width="600">

*Real-time event log (left) · Browser-based firmware flashing (right)*

All significant events are recorded — mode changes, component activations, errors, and warnings. OTA (Over-The-Air) updates allow flashing new firmware directly from the browser without physical access to the hardware.

---

## Technical Specifications

| Parameter | Value |
|---|---|
| **Microcontroller** | ESP32-S3, dual-core, 240 MHz |
| **Display** | Nextion touchscreen 3.5", 320×240px |
| **Connectivity** | WiFi 802.11 b/g/n + UART (display) |
| **Sensors** | DHT22 (temperature & humidity), PIR (motion) |
| **Outputs** | Compressor · Heater · Dehumidifier · Fan · Lighting |
| **Fan Control** | PWM speed + programmable duty cycles |
| **Lighting** | Automatic (PIR) or manual — configurable on-screen |
| **Web Interface** | Responsive HTML/CSS/JS, no app required |
| **Logging** | Circular buffer in memory, accessible over WiFi |
| **History** | Timestamped T/RH data storage |
| **OTA Updates** | Browser-based firmware flashing |
| **Time Sync** | NTP synchronization over WiFi |

---

## Firmware Architecture

The firmware is built on a modular manager architecture, enabling clean separation of concerns and straightforward extensibility:

- `ControlManager` — Core logic, mode switching, adaptive climate control
- `SensorManager` — DHT22 polling, PIR detection
- `DisplayManager` — Nextion screen rendering and touch event handling
- `WebServerManager` — HTTP server, REST endpoints, OTA handler
- `StorageManager` — History persistence and circular log buffer
- `RTCManager` — Time-keeping and NTP synchronization
- `StatusManager` — System state: `NORMAL` / `WARNING` / `ERROR` / `FALLBACK`
- `WiFiManager` — Connection management with captive portal for initial setup

The system is designed with reliability and ease of maintenance as primary goals. The modular architecture makes it straightforward to add new modes or extend functionality without touching unrelated subsystems.

---

## Hardware

### Control Panel

<img src="docs/images/3d-print-panel.jpg" width="600">

*3D printed control panel — color matched to the display case model*

The control panel is 3D printed and finished to match the color of the chosen display case model.

### Production

<img src="docs/images/products.jpg" width="600">

*First production batch*

---

## License

This project is proprietary. All rights reserved.
