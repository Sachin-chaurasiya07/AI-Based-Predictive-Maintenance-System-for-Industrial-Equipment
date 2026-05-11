AI-Based Predictive Maintenance System for Industrial Equipment

> An end-to-end ML platform that ingests real-time sensor data to predict equipment failures, estimate Remaining Useful Life (RUL), and automate maintenance workflows — reducing unplanned downtime and operational costs.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [System Architecture](#system-architecture)
- [Getting Started](#getting-started)
- [Project Structure](#project-structure)
- [ML Models](#ml-models)
- [Dashboard](#dashboard)
- [API Reference](#api-reference)
- [Future Scope](#future-scope)

---

## Overview

Industrial equipment failure leads to costly unplanned downtime. This system uses machine learning on multivariate sensor data (temperature, vibration, pressure) to:

- **Predict failures** before they happen
- **Estimate Remaining Useful Life (RUL)** of equipment
- **Trigger automated maintenance alerts**
- **Visualize health trends** on a real-time dashboard
- **Generate automated reports** for maintenance teams

---

## ✨ Features

| Feature | Description |
|---|---|
| 📤 Sensor Data Upload | Upload CSV/JSON sensor data via UI or REST API |
| 🔴 Failure Prediction | Binary classification — will the machine fail in the next N cycles? |
| ⏳ RUL Prediction | Regression model to estimate remaining useful life |
| 🔔 Maintenance Alerts | Automated email/webhook alerts when risk exceeds threshold |
| 📊 Real-Time Dashboard | Live equipment health monitoring with interactive charts |
| 📄 Report Generation | Auto-generated PDF/Excel maintenance reports |
| 📈 Trend Visualization | Historical failure trends and anomaly detection |

---

## 🛠 Tech Stack

### Frontend
- **React.js** — Component-based UI
- **JavaScript (ES6+)**
- **Tailwind CSS** — Utility-first styling

### Backend
- **FastAPI** — High-performance REST API (async)
- **Python 3.10+**

### ML / Data Science
- **Scikit-learn** — Random Forest, XGBoost, Linear models
- **Pandas** — Data wrangling and preprocessing
- **NumPy** — Numerical computation

### Database
- **PostgreSQL** — Structured sensor data and alert logs

### Dashboard & Visualization
- **Plotly Dash** / **Power BI** — Interactive maintenance dashboards

### DevOps / Bonus
- **Docker** — Containerized deployment
- **Azure** — Cloud hosting and storage
- **PySpark** — Large-scale sensor data processing (optional)

---

## 🏗 System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        Frontend (React.js)                   │
│         Upload Data │ View Dashboard │ Manage Alerts         │
└────────────────────────────┬────────────────────────────────┘
                             │ REST API
┌────────────────────────────▼────────────────────────────────┐
│                      FastAPI Backend                         │
│   /upload  │  /predict  │  /rul  │  /alerts  │  /report     │
└──────┬─────────────┬──────────────┬──────────────────────────┘
       │             │              │
┌──────▼──────┐ ┌────▼──────┐ ┌────▼──────────┐
│  PostgreSQL │ │  ML Models │ │  Report Engine│
│  (Sensor DB)│ │  (sklearn) │ │  (PDF/Excel)  │
└─────────────┘ └───────────┘ └───────────────┘
```

---

## 🚀 Getting Started

### Prerequisites

- Python 3.10+
- Node.js 18+
- PostgreSQL 14+
- Docker (optional)

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/predictive-maintenance.git
cd predictive-maintenance
```

### 2. Backend Setup

```bash
cd backend
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

Configure environment variables:

```bash
cp .env.example .env
# Edit .env with your DB credentials and settings
```

Run database migrations and start the server:

```bash
alembic upgrade head
uvicorn main:app --reload --port 8000
```

API docs will be available at: `http://localhost:8000/docs`

### 3. Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

App will run at: `http://localhost:5173`

### 4. Docker (Optional)

```bash
docker-compose up --build
```

---

## 📁 Project Structure

```
predictive-maintenance/
│
├── frontend/                    # React.js application
│   ├── src/
│   │   ├── components/          # Reusable UI components
│   │   ├── pages/               # Dashboard, Upload, Alerts
│   │   └── api/                 # Axios API calls
│   └── package.json
│
├── backend/                     # FastAPI application
│   ├── main.py                  # App entry point
│   ├── routers/                 # API route handlers
│   │   ├── predict.py
│   │   ├── upload.py
│   │   └── reports.py
│   ├── models/                  # SQLAlchemy DB models
│   ├── ml/                      # ML model training & inference
│   │   ├── train.py
│   │   ├── predict.py
│   │   └── preprocess.py
│   └── requirements.txt
│
├── notebooks/                   # EDA and model experiments
│   ├── EDA.ipynb
│   └── model_training.ipynb
│
├── data/                        # Sample datasets
│   └── sample_sensor_data.csv
│
├── docker-compose.yml
└── README.md
```

---

## 🤖 ML Models

### Failure Prediction (Classification)

| Model | Accuracy | F1-Score | Notes |
|---|---|---|---|
| Random Forest | ~92% | ~0.91 | Best generalization |
| XGBoost | ~94% | ~0.93 | Best overall performance |
| Logistic Regression | ~85% | ~0.84 | Baseline |

**Features used:** rolling mean/std of temperature, vibration, pressure; cycle count; operational mode.

### RUL Prediction (Regression)

| Model | RMSE | MAE |
|---|---|---|
| Gradient Boosting Regressor | ~12.4 | ~9.1 |
| LSTM (planned) | — | — |

### Data Preprocessing Pipeline

```
Raw Sensor CSV
    → Missing value imputation
    → Outlier detection (IQR / Z-score)
    → Rolling window feature engineering
    → Min-Max normalization
    → Train/Test split (stratified)
    → Model training + cross-validation
```

---

## 📊 Dashboard

The real-time monitoring dashboard provides:

- **Equipment Health Score** — aggregated risk metric per machine
- **Failure Probability Gauge** — current failure likelihood
- **RUL Timeline** — estimated useful life remaining
- **Sensor Trend Charts** — temperature, vibration, pressure over time
- **Alert Log** — history of triggered maintenance alerts
- **Downloadable Reports** — PDF/Excel exports for maintenance teams

---

## 📡 API Reference

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/upload` | Upload sensor data CSV |
| `POST` | `/api/predict` | Get failure prediction |
| `POST` | `/api/rul` | Get RUL estimate |
| `GET` | `/api/alerts` | Fetch all maintenance alerts |
| `GET` | `/api/report/{machine_id}` | Generate maintenance report |
| `GET` | `/api/dashboard` | Fetch aggregated dashboard data |

---

## 🔮 Future Scope

- LSTM/Transformer-based deep learning for RUL prediction
- Real-time MQTT/Kafka sensor stream ingestion
- Multi-machine fleet monitoring
- Anomaly detection using Isolation Forest / Autoencoders
- Mobile push notifications for maintenance alerts
- PySpark integration for large-scale fleet analytics on Azure Databricks

---

## 🤝 Contributing

Pull requests are welcome. For major changes, please open an issue first to discuss what you would like to change.

---

## 📄 License

[MIT](LICENSE)
