# Omar Waled

**Embedded Systems, IoT & Full-Stack Cyber-Physical Software Engineer**

[![Focus](https://img.shields.io/badge/Focus-Cyber--Physical_Digital_Twins-0F172A?style=flat-square)](https://github.com/OmarWaled21)
[![Firmware](https://img.shields.io/badge/Firmware-ESP32_%7C_FreeRTOS_%7C_C%2B%2B17-E7352C?style=flat-square&logo=espressif&logoColor=white)](https://github.com/OmarWaled21)
[![Backend](https://img.shields.io/badge/Backend-Python_%7C_FastAPI_%7C_Django-009688?style=flat-square&logo=fastapi&logoColor=white)](https://github.com/OmarWaled21)
[![Frontend](https://img.shields.io/badge/Frontend-Next.js_%7C_TypeScript_%7C_Three.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)](https://github.com/OmarWaled21)
[![DevOps](https://img.shields.io/badge/DevOps-Docker_%7C_GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)](https://github.com/OmarWaled21)

---

## Executive Profile

I design and deliver production-grade **edge-to-cloud cyber-physical systems** that connect deterministic **ESP32 / FreeRTOS C++17** field hardware with **Python (FastAPI / Django)** domain engines and **Next.js / TypeScript / Three.js** real-time operational digital twins.

My engineering approach emphasizes **hardware-enforced safety**, **strict SOLID layering**, and **automated cross-tier verification** — pairing external 555 hardware watchdogs, NVS offline ring buffers, and host-native Unity C++ tests on the edge with typed REST/WebSocket/MQTT APIs and offline-resilient client simulators in the cloud.

---

## Edge-to-Cloud Cyber-Physical Engineering Stack

```mermaid
flowchart LR
    Field["Sensors, RFID & Actuators (I2C, SPI, ADC1, Relays)"] --> Edge["ESP32 / FreeRTOS C++17 Edge Core (Safety FSM, NVS FIFO, 555 Watchdog)"]
    Edge -->|"MQTT / WebSockets / HTTP Batch"| Transport["Ingestion & Real-Time Broker Layer"]
    Transport --> Backend["Python Domain Backend (FastAPI / Django / SQLAlchemy)"]
    Backend -->|"1 Hz WebSocket & REST JSON"| Frontend["Next.js / TypeScript Digital Twin (Three.js 3D, SVG CAD, Offline Simulator)"]
    Edge -.->|"Host-Native Unity CI"| Quality["GitHub Actions & Docker Verification"]
    Backend -.->|"Pytest Unit & Integration"| Quality
    Frontend -.->|"TypeScript, ESLint & Vitest"| Quality
```

---

## Core Technical Capabilities

| Engineering Layer | Primary Technologies | Architectural Practices |
| :--- | :--- | :--- |
| **Embedded & Edge Firmware** | ESP32-WROOM-32, FreeRTOS, C++17, PlatformIO, Unity | Hardware-independent domain headers, ADC1/Wi-Fi RF partitioning, IRAM ISRs, DS3231 RTC epoch guards, NVS POD ring buffers, external 555 hardware watchdogs |
| **Backend & Domain Engines** | Python 3.12, FastAPI, Django, Django Channels, SQLAlchemy 2, Pydantic v2 | Repository & Service abstractions (SOLID), deterministic safety FSMs, piecewise scoring/efficiency models, EU ESPR JSON-LD generation, cooldown alert deduplication |
| **Frontend & Digital Twins** | Next.js, React, TypeScript, Three.js / React Three Fiber, Tailwind CSS | Interactive 3D spatial twins, 2D SVG P&ID schematics, custom state hooks, hybrid WebSocket clients with deterministic client-side offline simulation fallback |
| **Messaging, Data & DevOps** | MQTT, WebSockets, REST, SQLite, PostgreSQL, Redis, Docker, GitHub Actions | Multi-stage Docker Compose stacks, automated 3-tier CI pipelines (Pytest + Vitest/TSC + PlatformIO native Unity), zero-secret `.env.example` workflows |

---

## Flagship Pinned Repositories

| Repository | Domain | Core Stack | Key Engineering Differentiator |
| :--- | :--- | :--- | :--- |
| **[agrotwin-3d-irrigation-platform](https://github.com/OmarWaled21/agrotwin-3d-irrigation-platform)** | Precision Irrigation & Fertigation Digital Twin | ESP32 C++17, FastAPI, Next.js, Three.js, MQTT, WS | 14-state zero-deadhead / water-hammer hydraulic FSM, FAO-56 Penman-Monteith closed loop, SHA-256 offline edge schedules |
| **[smart-factory-rfid-digital-twin](https://github.com/OmarWaled21/smart-factory-rfid-digital-twin)** | Apparel & Textile Shop-Floor Digital Twin | ESP32 C++17, FastAPI, Next.js, TypeScript, WS | 6-level strict-priority RFID scan router, multi-pass rework & supervisor bypass, EU ESPR JSON-LD Digital Product Passport |
| **[iot-apiary-telemetry-ai](https://github.com/OmarWaled21/iot-apiary-telemetry-ai)** | Precision Apiculture & Behavioral AI | ESP32 Deep-Sleep C++17, FastAPI, Next.js, SQLAlchemy | ~63% radio energy reduction (`0.877 mA` avg) via 460B NVS batching, dual BME280/BME680 modal filtering, 5-interval acoustic AI |
| **[aquaculture-iot-control-suite](https://github.com/OmarWaled21/aquaculture-iot-control-suite)** | Smart Aquaculture Monitoring & Actuation | ESP32 C++17, FastAPI, WebSockets, Next.js, MQTT | 5-tier dual-aerator arbitration, feeder safety FSM with 90% mass verification, EC/pH pulse dosing & trapezoidal kWh economics |

### 1. [agrotwin-3d-irrigation-platform](https://github.com/OmarWaled21/agrotwin-3d-irrigation-platform)
- **14-State Hydraulic Safety FSM**: Enforces leaf-to-root valve-before-pump startup (preventing deadhead pressure spikes) and pump-before-valve draining shutdown (latching `SAFE_STOP` with active valves held open if pump stop ACK times out).
- **FAO-56 Penman-Monteith Agronomy Loop**: Computes VPD, net radiation, $ET_0$, and crop $ET_c$ to dynamically shift `AUTO_SMART` soil-moisture hysteresis bounds across Clay and Sandy zones.
- **3D Three.js + 2D P&ID Digital Twin**: Live 1 Hz WebSocket telemetry into an interactive 3D farm canvas and 2D hydraulic CAD schematic with seamless client-side offline simulation fallback.
- **ESP32 Edge Safety Controller**: Pure C++17 `HydraulicEdgeLogic.h` verified on host with Unity, IRAM E-STOP/flow ISRs, 555 hardware watchdog heartbeat, and FIPS 180-4 SHA-256 verified 7-day offline schedules.

### 2. [smart-factory-rfid-digital-twin](https://github.com/OmarWaled21/smart-factory-rfid-digital-twin)
- **Deterministic RFID Terminal Firmware**: PN532 (VSPI) + ST7920 128x64 GLCD (U8g2) + DS3231 RTC + 64-slot zero-heap NVS FIFO backlog with anti-flapping threshold and 555 hardware watchdog supervision.
- **6-Level Strict-Priority Scan Router**: Deterministic routing across admin overrides, station-bound stage completions, operator login/logout, bundle allocation, multi-pass rework, and final QC deficit checks.
- **Piecewise Efficiency & EU ESPR Passport**: Three-segment stage efficiency curve rolled up to worker/hall KPIs, paired with GS1 mod-10 GTIN-14 JSON-LD Digital Product Passports.

### 3. [iot-apiary-telemetry-ai](https://github.com/OmarWaled21/iot-apiary-telemetry-ai)
- **Ultra-Low-Power Edge Architecture**: Wakes every `300 s` with `WIFI_OFF` to log `44-byte` POD telemetry records in NVS (`MAX_QUEUED = 10`), activating Wi-Fi once every `1800 s` supercycle for batch upload, NTP RTC sync, and OTA checks (`~95 days` on `2,500 mAh`).
- **Dual-Sensor Modal Filtering & MOX Calibration**: Cross-validates BME280 (`0x76`) and BME680 (`0x77`) with a 10-sample modal cluster filter and median-rejected MOX CO2 estimation (`400..5000 ppm`).
- **Behavioral AI & Alert Deduplication**: Evaluates 7 colony behavioral indicators (`queen_status`, `disease_risk`, `honey_robbing`, `active_fanning`, `winter_cluster`, `foraging_status`, `population_estimate`) with `600 s` indexed alert cooldowns.

### 4. [aquaculture-iot-control-suite](https://github.com/OmarWaled21/aquaculture-iot-control-suite)
- **5-Tier Dual-Aerator Arbitration**: Deterministic priority across `MANUAL_CLASSIC` (hardware bypass), `MANUAL_SMART` (120-min auto-expiry + dual-aerator sync), `TIMER` (midnight wrap-around), `LUX` hysteresis, and `AUTO` (DO/NH3 hysteresis) with 15 s AC phase-loss fault detection.
- **FastAPI & WebSocket Control Backend**: Combines typed REST APIs, a 1 Hz `/ws/aqua` WebSocket stream, SQLAlchemy persistence, EC/pH periodic pulse dosing (30 s cooldown + sensor validity cutoff), feeder 90% dispense verification, and trapezoidal kWh commercial slab billing.
- **Next.js Operational Console**: Live multi-pond telemetry cards, aerator control matrix, feeder safety console, and cycle bio-economics KPIs (`Cost/kg`, `ROI %`, `Break-Even Weight`) with deterministic offline simulation fallback.

---

## Engineering Standards Across All Repositories

1. **Decoupled Domain Cores (SOLID & DIP)**: Business rules, hydraulic/factory FSMs, and embedded C++17 edge logic live in hardware- and framework-independent modules tested without physical microcontrollers or live databases.
2. **Continuous Multi-Tier Verification**: Every repository includes a 3-job `.github/workflows/ci.yml` pipeline validating backend (`pytest`), frontend (`tsc`, `eslint`, `vitest`, production build), and edge logic (`pio test -e native`).
3. **Fail-Safe Hardware & Offline Continuity**: External 555 hardware watchdogs, NVS FIFO buffers, RTC epoch sanity checks (`year >= 2024`), and client-side digital twin simulators prevent single-point failures during network partitions.

---

## Connect

| Channel | Handle / Link |
| :--- | :--- |
| **GitHub** | `https://github.com/OmarWaled21` |
| **Email** | `omar.waled484@gmail.com` |
