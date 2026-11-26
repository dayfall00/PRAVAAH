# PRAVAAH — Induction Furnace Energy Optimization Platform

PRAVAAH is a computational modeling and energy-optimization platform for **steel/metal billet induction heating furnaces**. It combines a physics-based thermal/electromagnetic simulator, a **CNN-LSTM surrogate model**, and a **Deep Q-Network (DQN) reinforcement learning optimizer** behind a **FastAPI** service and interactive what-if dashboard to minimize Specific Energy Consumption (SEC) while preserving billet temperature uniformity.

> **Project Status:** Active Development (Major Project, B.Tech CSE 2028) — Modular Python 3-zone thermal simulator and dataset pipeline in progress.

---

## Architecture Overview

PRAVAAH follows a **4-stage modeling & optimization pipeline** paired with a **6-layer industrial application stack**:

### 4-Stage Modeling & Optimization Pipeline
1. **Industrial Data Acquisition & Preprocessing**
   - Ingests power profiles across four inductor groups, billet position and feed movement, outlet pyrometer readings, and plant tariff/operating schedules.
   - Handles missing/noisy sensor readings, time-series synchronization, and feature engineering.
2. **Physics-Based Digital Twin & Simulator**
   - Modular Python simulator organized into `simulator/electromagnetic/`, `simulator/thermal/`, and `simulator/energy/`.
   - Implements a **3-zone thermal model** (Centre, Middle, Surface) with energy-conservation verification to generate calibrated simulation trajectories.
3. **Deep-Learning Surrogate Model (`CNN-LSTM`)**
   - Ingests multi-channel time-series inputs (`200` time steps × `5` channels: billet position + 4 inductor group powers).
   - Predicts `50`-point billet temperature profiles as a fast differentiable/computable proxy for finite-element thermal simulations.
4. **Reinforcement Learning Optimizer (`DQN`)**
   - Deep Q-Network agent optimizing inductor power schedules across non-overlapping `20`-second control windows (`+10%`, `-10%`, `+15%`, `-15%`, or switch off).
   - Balances energy reduction against outlet temperature targets and thermal uniformity constraints.

### 6-Layer Industrial System Stack
| Layer | Responsibilities |
| :--- | :--- |
| **1. Industrial Data Sources** | Energy meters, furnace sensors, production schedules, utility tariffs |
| **2. Data Ingestion** | IoT Gateway / REST API, CSV & Excel upload, validation & sync |
| **3. Data Processing** | Denoising, feature engineering, energy KPIs, processed data store |
| **4. Intelligence & Optimization** | Load/temperature forecasting, anomaly detection, DQN scheduler, what-if analysis |
| **5. Application Layer** | FastAPI backend, React dashboard, recommendations, reports & alerts |
| **6. Human-in-the-Loop Users** | Plant Manager, Energy Manager, Machine Operator feedback loop |

---

## Planned Repository Structure

```text
PRAVAAH/
├── simulator/
│   ├── electromagnetic/    # Inductor power & eddy-current heating models
│   ├── thermal/            # 3-zone (Centre, Middle, Surface) heat transfer
│   └── energy/             # SEC, energy-conservation & tariff calculations
├── models/
│   ├── surrogate/          # CNN-LSTM temperature profile predictor
│   └── rl_optimizer/       # DQN agent & 20s-window control environment
├── api/                    # FastAPI backend endpoints & schemas
├── frontend/               # React what-if & schedule visualization dashboard
├── data/                   # Reference & generated simulation trajectories
├── tests/                  # Energy-conservation & model validation tests
└── README.md
```

---

## Tech Stack

- **Simulation & Scientific Computing:** Python, NumPy, Pandas, SciPy
- **Deep Learning & RL:** PyTorch (CNN-LSTM, Deep Q-Network)
- **Backend & Storage:** FastAPI, PostgreSQL
- **Frontend:** React, TypeScript

---

## Roadmap

- [x] System architecture, 4-stage pipeline design, and simulator module layout
- [ ] Complete 3-zone Python thermal simulator with energy-conservation validation tests
- [ ] Generate benchmark billet heating trajectory dataset
- [ ] Train and evaluate CNN-LSTM surrogate model (target RMSE < 5°C)
- [ ] Train DQN power-schedule optimizer and benchmark energy savings
- [ ] Expose FastAPI inference/optimization endpoints and React what-if dashboard

---

## Author

**Aditya Bhardwaj** — B.Tech CSE, PSIT Kanpur (2024–2028)  
[GitHub](https://github.com/dayfall00)
