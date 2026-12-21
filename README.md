# Smart Soil Health Monitoring System

> **"Healthy Soil, Better Crops, Sustainable Future."**

A complete, production-style IoT & AI-assisted agricultural technology platform built with **FastAPI**, **SQLAlchemy 2.0**, **PostgreSQL** (with automatic local SQLite fallback), **WebSockets**, **ESP32 hardware readiness**, and a modular **Green & White SaaS Frontend**.

---

## Key Features

- **Professional Commercial Landing Page**: Hero photography, ESP32 architecture illustration, live platform statistics, features, workflow, and responsive navigation.
- **Role-Based JWT Authentication**: Registration, login, logout, password recovery, profile management, and Farmer vs. Administrator access control.
- **Interactive Farmer Dashboard**: KPI cards, Today / Last 7 Days / Last 30 Days / Custom Date filters, Soil Health Gauge, Moisture & pH trend charts, NPK target comparison, live sensor monitoring, alerts, and recommendations.
- **8-Parameter Soil Health Monitoring**: Tracks Soil Moisture, Soil pH, Soil Temperature, Nitrogen (N), Phosphorus (P), Potassium (K), Air Temperature, and Air Humidity with dynamic crop- and soil-specific `GREEN` / `YELLOW` / `RED` status badges.
- **Transparent Rule-Based AI Soil Analysis**: Deterministic 0–100 health scoring engine showing exact factor weights, deficiencies, excesses, irrigation guidance, soil amendments, and fertilizer plans.
- **Agronomic Crop Recommendation**: Evaluates suitability percentages across 10 supported crops (`Rice`, `Wheat`, `Maize`, `Sugarcane`, `Cotton`, `Groundnut`, `Tomato`, `Turmeric`, `Banana`, `Millets`).
- **Farm & ESP32 IoT Device Management**: Multi-farm CRUD, one-time API key provisioning (`X-Device-Key`), key rotation, calibration offsets, and hardware ingestion (`POST /api/iot/readings`).
- **Real-Time Simulation & WebSockets**: Background IoT simulator clearly marked **`DEMO DATA`**, plus live WebSocket streaming (`/ws/sensors`).
- **Alerts, Analytics & PDF/CSV Reports**: Automatic threshold alerting, daily/weekly/monthly aggregations, farm comparisons, and downloadable **PDF** and **CSV** reports.
- **Administrator Console**: Platform KPIs, farmer status management, device connectivity monitor, system alerts, and audit activity logs.

---

## Project Structure

```text
soil-health-monitoring/
├── frontend/
│   ├── index.html
│   ├── assets/hero-farm.jpg
│   └── src/
│       ├── charts/          # Interactive SVG gauges, trend & NPK charts
│       ├── components/      # Reusable icons
│       ├── context/         # Reactive auth store
│       ├── hooks/           # WebSocket live telemetry client
│       ├── layouts/         # Responsive SaaS sidebar & topbar shell
│       ├── pages/           # Landing, Auth, Dashboard, Monitoring, Analysis, Crops, Farms, Devices, Alerts, Analytics, Admin
│       ├── services/        # Authenticated API client & file downloader
│       ├── styles/          # Green & white AgTech design system
│       └── utils/           # Formatting, escaping, toast notifications
├── backend/
│   ├── main.py              # FastAPI entry point, lifespan, WebSocket, SPA hosting
│   ├── requirements.txt
│   ├── alembic.ini
│   ├── alembic/
│   ├── app/
│   │   ├── api/             # REST endpoints
│   │   ├── core/            # Settings & JWT/bcrypt/API-key security
│   │   ├── database/        # Async SQLAlchemy engine & session
│   │   ├── models/          # 9 ORM models
│   │   ├── schemas/         # Pydantic v2 schemas
│   │   ├── services/        # Agronomy, AI analyzer, Crop advisor, Alerts, Simulator, PDF/CSV Reports
│   │   └── websocket/       # ConnectionManager
│   └── tests/               # Pytest end-to-end API test suite
├── iot/
│   ├── esp32/               # Arduino IDE firmware (soil_monitor_esp32.ino)
│   └── simulation/          # Standalone ESP32 protocol test simulator
├── docs/                    # Hardware setup & API architecture docs
└── docker-compose.yml       # PostgreSQL 16 + FastAPI stack
```

---

## Quick Start (Local Development)

### 1. Install Dependencies
```bash
cd soil-health-monitoring/backend
pip install -r requirements.txt
```

### 2. Run the Application
By default, if `DATABASE_URL` is not overridden, the backend initializes a local SQLite database (`soil_health.db`) and seeds demo accounts, 3 farms, 3 ESP32 devices, and 30 days of `DEMO DATA` telemetry automatically.

```bash
cd soil-health-monitoring/backend
uvicorn main:app --host 127.0.0.1 --port 8000 --reload
```

Open **http://127.0.0.1:8000** in your browser (Swagger API docs at **http://127.0.0.1:8000/docs**).

### Demo Credentials
- **Farmer Account**: `farmer@smartsoil.io` / `Farmer@123`
- **Admin Account**: `admin@smartsoil.io` / `Admin@123`

---

## PostgreSQL Setup (Production / Docker)

Using Docker Compose:
```bash
cd soil-health-monitoring
docker compose up --build
```

Or connect to an existing PostgreSQL instance by copying `backend/.env.example` to `backend/.env` and setting:
```env
DATABASE_URL=postgresql+asyncpg://postgres:postgres@localhost:5432/soil_health_db
```

---

## Testing Instructions

Run the automated backend integration test suite covering authentication, RBAC, farms, ESP32 provisioning & ingestion, rule-based soil analysis, crop recommendation, alerts, analytics, and PDF/CSV exports:

```bash
cd soil-health-monitoring/backend
pytest -v
```

Test standalone ESP32 hardware-protocol ingestion against a running server:
```bash
python soil-health-monitoring/iot/simulation/run_simulator.py --server http://127.0.0.1:8000 --device-id SOIL_ESP32_001 --device-key sshm_demo_esp32_001_key
```
