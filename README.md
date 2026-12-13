# SeaGuard AI

SeaGuard helps an analyst decide which vessels to investigate first. It turns Automatic Identification System (AIS) position reports into tracks, flags unusual movements and estimates when two vessels will come closest.

The reference recording covers **212 vessels and approximately 12,334 position reports** in New York Harbor on June 14, 2024. The replay simulator lets you watch that traffic unfold at an accelerated pace.

[Run locally](#running-seaguard-locally) · [Explore the architecture](#system-architecture) · [Review the tests](#development-quality-gates)

## Code walkthrough

- **How does a recording become a live feed?** The [replay module](backend/src/seaguard/ingestion/replay.py) groups observations into batches, shifts timestamps and maps vessel identifiers to synthetic ones.
- **How close will two ships get?** The [geometry calculations](backend/src/seaguard/collision/geometry.py) estimate the closest point of approach and the time until it occurs. The [encounter engine](backend/src/seaguard/collision/engine.py) applies risk thresholds to candidate pairs.
- **Which alerts should an analyst review first?** [Hybrid investigation priority](#6-hybrid-investigation-priority) explains how movement rules and Isolation Forest scores contribute to the ranking.

**Status:** Active development  
**Current platform:** Milestones 0–10 complete  
**Live AIS replay simulator:** Complete  
**Next milestone:** Milestone 11 — Behaviour & Route Intelligence

---

## Overview

SeaGuard AI is a full-stack maritime intelligence platform built around **Automatic Identification System (AIS)** vessel data.

The project is designed to turn raw vessel-position observations into structured, explainable operational intelligence rather than simply displaying ships on a map.

SeaGuard combines:

- AIS validation and normalization
- Vessel trajectory and movement feature engineering
- Deterministic rule-based anomaly detection
- Unsupervised machine-learning anomaly scoring with Isolation Forest
- Hybrid rule + ML investigation prioritization
- CPA/TCPA collision intelligence
- PostgreSQL/PostGIS persistence
- FastAPI REST API
- React + TypeScript + Leaflet operational dashboard
- Current vs Historical operational semantics
- Historical playback
- Continuous file ingestion
- Accelerated historical AIS replay for live-like demonstrations

The current architecture is a **modular monolith**: one backend application with clearly separated AIS, ingestion, ML, risk, collision, API, and persistence modules.

---

## System Architecture

![SeaGuard AI System Architecture](docs/seaguard-ai-system-architecture.png)

```text
Historical AIS CSV
        │
        ├───────────────► Live AIS Replay Simulator
        │                   ├─ timestamp remapping
        │                   ├─ accelerated delivery
        │                   └─ synthetic MMSI isolation (990...)
        │
        ▼
data/incoming/
        │
        ▼
DirectoryAISWatcher
        │
        ├─ file-stability checks
        ├─ SHA-256 content identity
        └─ persistent import-job registry
        │
        ▼
process_discovered_file()
        │
        ▼
import_clean_ais_csv()
        │
        ▼
PostgreSQL + PostGIS
        │
        ├─ vessels
        ├─ ais_messages
        ├─ anomaly_alerts
        ├─ risk_assessments
        ├─ collision_encounters
        └─ import_jobs
        │
        ▼
run_live_analytics()
        │
        ├─ trajectory context + feature engineering
        ├─ deterministic anomaly detection
        ├─ Isolation Forest scoring
        ├─ hybrid investigation priority
        └─ CPA/TCPA collision analysis
        │
        ▼
Operational Time Model
        │
        ├─ CURRENT    → AIS watermark - 15 minutes
        └─ HISTORICAL → playback / retained evidence
        │
        ▼
FastAPI REST API
        │
        ▼
React + TypeScript + Leaflet Dashboard
```

---

# Core Capabilities

## 1. Continuous AIS Ingestion

SeaGuard watches an incoming directory for new AIS CSV files and processes them automatically.

```text
data/incoming/
      ↓
DirectoryAISWatcher
      ↓
file-stability check
      ↓
SHA-256 content identity
      ↓
ImportJob registry
      ↓
AIS import
      ↓
automatic analytics
```

The ingestion workflow provides:

- Automatic CSV discovery
- Stability checks before reading files
- SHA-256 content hashing
- Duplicate-content protection
- Persistent import-job tracking
- Retry-safe processing
- Import state tracking
- Idempotent ingestion behaviour
- Automatic post-import analytics

A successful AIS import and successful analytics execution are deliberately treated as separate outcomes.

If analytics fails after valid AIS data has already been persisted, the import is retained rather than rolled back.

---

## 2. AIS Validation and Persistence

The importer validates core AIS fields including:

- MMSI
- Timestamp
- Latitude
- Longitude
- SOG
- COG
- Heading
- Navigation status
- Vessel metadata when available

MMSIs are normalized as nine-digit identifiers.

AIS observations are persisted in PostgreSQL, with positions stored as **PostGIS geography points using SRID 4326**.

Important persisted entities:

```text
vessels
ais_messages
anomaly_alerts
risk_assessments
collision_encounters
import_jobs
```

AIS-message identity is protected at the database level using:

```text
vessel_id
timestamp
latitude
longitude
```

---

## 3. Trajectory & Movement Feature Engineering

SeaGuard reconstructs movement features from consecutive AIS observations **per vessel**.

Current derived features include:

```text
elapsed_seconds
reporting_gap_minutes
distance_nm
calculated_speed_knots
speed_difference_knots
course_change_degrees
heading_change_degrees
acceleration_knots_per_minute
absolute_acceleration_knots_per_minute
turn_rate_degrees_per_minute
nonpositive_time_interval
```

Circular course and heading changes are handled correctly.

For example:

```text
359° → 1° = 2°
```

rather than:

```text
358°
```

This feature layer is shared by both deterministic anomaly detection and ML scoring.

---

## 4. Explainable Rule-Based Anomaly Detection

SeaGuard currently persists seven rule-based anomaly types.

| Anomaly | Purpose |
|---|---|
| `reporting_gap` | Detect unusually long reporting intervals |
| `position_jump` | Detect physically implausible movement |
| `speed_mismatch` | Compare reported SOG with calculated movement speed |
| `rapid_course_change` | Detect large course changes while moving |
| `rapid_heading_change` | Detect large heading changes while moving |
| `extreme_acceleration` | Detect extreme speed change over short intervals |
| `nonpositive_interval` | Detect invalid or non-positive chronological intervals |

Representative default thresholds include:

```text
Reporting gap               > 15 minutes
Position-jump implied speed > 60 knots
Speed disagreement          > 15 knots
Course change               > 90°
Heading change              > 90°
Maximum turn interval       = 10 minutes
Minimum turn speed          = 3 knots
Extreme acceleration        > 8 knots/minute
```

Each alert stores explainable evidence such as:

```text
anomaly_type
severity
metric_name
metric_value
threshold
message
```

The objective is to provide an operator with interpretable evidence rather than an opaque alert.

---

## 5. Isolation Forest ML Anomaly Detection

SeaGuard uses **scikit-learn Isolation Forest** for unsupervised movement-anomaly scoring.

The model operates on engineered AIS behaviour features such as:

- SOG
- Reporting gap
- Travelled distance
- Calculated speed
- Speed disagreement
- Course change
- Heading change
- Acceleration
- Turn rate

The live pipeline does **not** retrain the model on every small incoming file.

Instead, SeaGuard builds a stable reference baseline from the dense historical recording and uses that detector to score newly ingested observations.

```text
Historical reference recording
        ↓
Feature engineering
        ↓
Fit Isolation Forest
        ↓
Calibrate percentile distribution
        ↓
Cache detector + assessor
        ↓
Score new incoming AIS
```

The ML score represents **statistical unusualness**, not the probability that a vessel is dangerous.

---

## 6. Hybrid Investigation Priority

SeaGuard combines deterministic rule evidence with ML evidence into an explainable investigation-priority layer.

Current levels:

```text
low
medium
high
critical
```

Persisted hybrid assessments include:

```text
ml_anomaly_score
ml_anomaly_percentile
rule_flag_count
rule_severity
detector_agreement
risk_level
risk_reasons
assessment_version
```

Current assessment version:

```text
hybrid-v1
```

`detector_agreement` records whether both the deterministic rules and the ML detector identified elevated evidence.

The resulting level is an **investigation priority**, not a probability of danger, wrongdoing, or collision.

---

## 7. CPA / TCPA Collision Intelligence

SeaGuard includes a vessel-to-vessel collision-analysis subsystem based on relative motion.

It calculates:

- Current separation
- CPA — Closest Point of Approach
- TCPA — Time to Closest Point of Approach
- Relative speed
- Closing speed
- Relative bearing
- Collision priority
- Explanatory reasons

The collision subsystem includes dedicated modules for:

```text
collision/
├── candidates.py
├── current.py
├── engine.py
├── geometry.py
├── persistence.py
└── risk.py
```

Collision assessments use:

```text
low
medium
high
critical
```

Current assessment version:

```text
cpa-tcpa-v1
```

CPA/TCPA is treated as decision-support intelligence.

SeaGuard does **not** present it as:

- Collision probability
- A COLREGS determination
- A certified navigational warning

---

# Automatic Live Intelligence Pipeline

After a successful AIS import, SeaGuard runs the live analytics stages in dependency order:

```text
New AIS observations
        ↓
Trajectory context
        ↓
Rule-based anomaly persistence
        ↓
Isolation Forest scoring
        ↓
Hybrid-risk persistence
        ↓
CPA/TCPA collision snapshot
        ↓
Operational API state
```

Historical vessel context is loaded when necessary to calculate movement features, while analytics persistence is restricted to newly imported AIS observations where appropriate.

This allows continuous ingestion to behave as one operational pipeline rather than a collection of manually executed analysis scripts.

---

# Current vs Historical Semantics

A major architectural feature of SeaGuard is the explicit distinction between:

```text
latest-ever
```

and:

```text
currently active
```

## AIS Watermark

SeaGuard defines its operational clock from the AIS data itself:

```text
watermark = MAX(AISMessage.timestamp)
```

Current-mode data uses an active window:

```text
active cutoff = watermark - 15 minutes
```

This intentionally does **not** rely on:

```python
datetime.now()
```

That design keeps Current mode consistent for:

- True live AIS
- Delayed AIS
- Replayed recordings
- Synthetic feeds
- Development/test data

---

## Current Mode

Current mode can restrict:

- Active vessels
- Current anomaly alerts
- Current hybrid-risk assessments
- Current collision encounters

---

## Historical Mode

Historical data remains persisted and can be explored independently through:

- Vessel trajectories
- Playback snapshots
- Historical anomalies
- Historical hybrid risk
- Historical collision evidence

---

# Historical Playback

SeaGuard supports historical playback using:

```http
GET /api/v1/playback/bounds
GET /api/v1/playback/snapshot
```

The frontend supports playback controls including:

```text
Play
Pause
Scrub
1×
4×
16×
60×
```

Playback owns the map state while Historical mode is active.

Live polling resumes when the user exits playback.

The playback backend is designed to select the dense historical recording rather than allowing later synthetic/live test observations to stretch the playback range.

---

# Live AIS Replay Simulator

SeaGuard includes a development and demonstration simulator that replays historical AIS as a timed live-like feed.

```text
Historical AIS recording
        ↓
Load + sort observations
        ↓
Timestamp remapping
        ↓
Synthetic MMSI isolation
        ↓
Source-time batches
        ↓
Atomic CSV writes
        ↓
data/incoming/
        ↓
Normal SeaGuard watcher
```

## Why Synthetic MMSIs?

Replaying historical AIS observations onto a new simulation timeline with the original MMSI can incorrectly connect a simulated track to the vessel's older persisted trajectory.

SeaGuard therefore maps source vessels to deterministic synthetic MMSIs in the:

```text
990...
```

range by default.

This preserves:

- Trajectory geometry
- SOG
- COG
- Heading
- Vessel metadata
- Relative AIS timing

while isolating the simulation timeline from historical vessel identity.

---

## Replay Timing

The simulator preserves AIS timestamp intervals.

Replay speed changes **delivery cadence**, not internal trajectory time deltas.

Default example:

```text
--speed 60
--batch-seconds 300

300 source seconds / 60× = ~5 seconds between emitted batches
```

This prevents accelerated demonstrations from artificially inflating:

- Calculated speed
- Acceleration
- Turn rate
- Reporting-gap calculations
- CPA/TCPA calculations

Run the simulator:

```bash
cd backend

uv run python scripts/simulate_live_ais.py \
  ../data/processed/ais_sample/ais_sample_clean.csv \
  --speed 60 \
  --batch-seconds 300
```

Useful options include:

```text
--output-dir
--speed
--batch-seconds
--start-at
--max-batches
--prefix
--dry-run
--preserve-mmsi
```

`--preserve-mmsi` should only be used when original identity continuity is intentionally desired.

---

# REST API

SeaGuard exposes a FastAPI REST interface.

Interactive documentation is available at:

```text
/docs
/redoc
```

## Implemented Application Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/` | API metadata |
| GET | `/api/v1/health` | Application health |
| GET | `/api/v1/health/database` | PostgreSQL/PostGIS health |
| GET | `/api/v1/live/status` | Live ingestion and storage status |
| GET | `/api/v1/vessels` | List/search vessels |
| GET | `/api/v1/vessels/{mmsi}` | Vessel details |
| GET | `/api/v1/vessels/{mmsi}/trajectory` | Ordered vessel trajectory |
| GET | `/api/v1/positions/recent` | Latest position per vessel |
| GET | `/api/v1/anomalies` | Search anomaly alerts |
| GET | `/api/v1/risk` | List hybrid-risk assessments |
| GET | `/api/v1/risk/summary` | Hybrid-risk summary |
| GET | `/api/v1/risk/{mmsi}` | Vessel risk history |
| GET | `/api/v1/collisions` | List collision encounters |
| GET | `/api/v1/collisions/summary` | Collision summary |
| GET | `/api/v1/collisions/{mmsi}` | Vessel collision encounters |
| GET | `/api/v1/playback/bounds` | Historical playback range |
| GET | `/api/v1/playback/snapshot` | Historical fleet snapshot |

Many endpoints expose filters for MMSI, severity/risk level, pagination, time ranges, and Current-mode semantics.

Examples:

```text
active_only=true
active_window_minutes=15
current_only=true
```

---

# Frontend Dashboard

The frontend is built with:

- React
- TypeScript
- Vite
- Leaflet

Current capabilities include:

- Live vessel map
- Current/Historical mode handling
- Active vessel state
- Selected-vessel details
- Ordered vessel trajectories
- Anomaly investigation
- Hybrid-risk overview
- Detector-agreement information
- Collision queues
- Vessel collision history
- Correlated vessel event timeline
- Historical playback controls
- Operational live-status bar
- Approximately five-second Current-mode polling

The UI includes request guards and cancellation behaviour to reduce stale-request races and preserve stable selected-vessel state while data refreshes.

---

# Dataset

The primary historical recording currently used by SeaGuard contains approximately:

```text
12,334 AIS observations
212 vessels
Date: June 14, 2024
Area: New York Harbor
```

It is used for:

- AIS cleaning and validation
- Trajectory analysis
- Deterministic anomaly detection
- Isolation Forest reference training
- Hybrid-risk calibration
- Collision analysis
- Historical playback
- Live replay simulation

Additional test and simulated observations may exist in a development database, so local database counts can differ from the source recording.

---

# Technology Stack

## Backend

- Python 3.12
- FastAPI
- Pydantic
- pydantic-settings
- SQLAlchemy
- Alembic
- PostgreSQL
- PostGIS
- GeoAlchemy2
- psycopg
- pandas
- NumPy
- scikit-learn
- Isolation Forest
- `uv`
- pytest
- Ruff

## Frontend

- React
- TypeScript
- Vite
- Leaflet
- GeoJSON
- oxlint / project lint tooling

## Infrastructure & Workflow

- Docker
- Docker Compose
- PostgreSQL/PostGIS
- Git
- GitHub
- VS Code

---

# Repository Structure

```text
seaguard-ai/
│
├── backend/
│   ├── migrations/
│   │
│   ├── scripts/
│   │   ├── simulate_live_ais.py
│   │   ├── watch_ais_directory.py
│   │   ├── clean_ais.py
│   │   ├── import_ais.py
│   │   ├── detect_anomalies.py
│   │   ├── score_ais_ml.py
│   │   ├── assess_hybrid_risk.py
│   │   └── ...
│   │
│   ├── src/seaguard/
│   │   ├── ais/
│   │   ├── api/
│   │   ├── collision/
│   │   ├── core/
│   │   ├── db/
│   │   ├── ingestion/
│   │   ├── ml/
│   │   ├── risk/
│   │   └── visualization/
│   │
│   └── tests/
│
├── frontend/
│   ├── public/
│   └── src/
│       ├── api/
│       ├── components/
│       └── utils/
│
├── data/
│   └── processed/
│
├── docs/
│
├── compose.yaml
├── .env.example
└── README.md
```

---

# Running SeaGuard Locally

## Prerequisites

You will need:

- Git
- Docker + Docker Compose
- Python 3.12
- `uv`
- Node.js
- npm

---

## 1. Clone the Repository

Using SSH:

```bash
git clone git@github.com:Evang2/seaguard-ai.git
cd seaguard-ai
```

Or HTTPS:

```bash
git clone https://github.com/Evang2/seaguard-ai.git
cd seaguard-ai
```

---

## 2. Configure the Environment

Create the local environment file:

```bash
cp .env.example .env
```

The backend requires a PostgreSQL database URL.

The frontend origin defaults to:

```text
http://localhost:5173
```

---

## 3. Start PostgreSQL/PostGIS

```bash
docker compose up -d
```

---

## 4. Install Backend Dependencies

```bash
cd backend

uv sync
```

Run database migrations:

```bash
uv run alembic upgrade head
```

---

## 5. Start FastAPI

```bash
uv run uvicorn seaguard.main:app --reload
```

Swagger documentation:

```text
http://127.0.0.1:8000/docs
```

---

## 6. Start Continuous AIS Ingestion

In another terminal:

```bash
cd backend

uv run python scripts/watch_ais_directory.py
```

The watcher monitors:

```text
../data/incoming
```

by default.

---

## 7. Start the Frontend

In another terminal:

```bash
cd frontend

npm install
npm run dev
```

---

## 8. Optionally Start the Live AIS Simulator

```bash
cd backend

uv run python scripts/simulate_live_ais.py \
  ../data/processed/ais_sample/ais_sample_clean.csv \
  --speed 60 \
  --batch-seconds 300
```

---

# Development Quality Gates

## Backend

```bash
cd backend

uv run ruff format .
uv run ruff check .
uv run pytest -v
```

The latest verified Milestone 10 + simulator development run completed with:

```text
131 passed
1 skipped
```

---

## Frontend

```bash
cd frontend

npm run build
npm run lint
```

SeaGuard uses regression tests for architecture-level behaviour such as:

- Current vs Historical filtering
- Trajectory feature isolation by vessel
- Live-anomaly context handling
- Stable ML scoring
- Hybrid-risk persistence
- Collision persistence
- Collision Current semantics
- Ingestion retries and SHA-256 content identity
- Replay timestamp preservation
- Synthetic MMSI isolation

---

# Important Design Decisions

## AIS Watermark Instead of Wall-Clock Time

Current state is measured relative to the newest AIS observation in the database, not the server clock.

```text
watermark = MAX(AISMessage.timestamp)
```

This allows:

```text
live data
delayed data
replayed data
synthetic data
```

to share one operational time model.

---

## Historical Data Is Retained

Data does not disappear when it falls outside the Current window.

Operational freshness and historical evidence are separate concepts.

---

## Stable ML Baseline

The live Isolation Forest is not retrained on every small incoming batch.

New observations are scored against a stable historical reference distribution.

---

## Explainability Over Opaque Scores

Rule alerts expose:

```text
metric
value
threshold
severity
```

Hybrid risk exposes:

```text
ML percentile
rule evidence
detector agreement
risk reasons
```

Collision assessments expose:

```text
CPA
TCPA
separation
relative speed
closing speed
reasons
```

---

## Polling Before Push Transport

Current v1 uses approximately five-second frontend polling.

WebSockets/SSE remain a later milestone rather than adding distributed real-time complexity before it is necessary.

---

## Modular Monolith Before Microservices

SeaGuard currently keeps the backend in one deployable application while maintaining explicit domain boundaries.

This keeps development and testing manageable while leaving room for future service separation if scale eventually requires it.

---

# Project Roadmap

| Milestone | Area | Status |
|---|---|---|
| 0 | Project foundation | ✅ Complete |
| 1 | AIS ingestion and cleaning | ✅ Complete |
| 2 | Rule-based anomaly detection | ✅ Complete |
| 3 | Maritime persistence and REST API | ✅ Complete |
| 4 | Isolation Forest ML detection | ✅ Complete |
| 5 | Hybrid investigation priority | ✅ Complete |
| 6 | CPA/TCPA collision intelligence | ✅ Complete |
| 7 | Historical AIS playback | ✅ Complete |
| 8 | Continuous AIS ingestion | ✅ Complete |
| 9 | Live operational dashboard | ✅ Complete |
| 10 | Full live intelligence pipeline + Current/Historical semantics | ✅ Complete |
| — | Live AIS historical replay simulator | ✅ Complete |
| 11 | Behaviour & Route Intelligence | ⏭ Next |
| 12 | ML v2 | ⏳ Planned |
| 13 | Geospatial maritime intelligence | ⏳ Planned |
| 14 | Investigation workflow | ⏳ Planned |
| 15 | Authentication / RBAC | ⏳ Planned |
| 16 | WebSockets / SSE | ⏳ Planned |
| 17 | Production hardening | ⏳ Planned |
| 18 | Deployment | ⏳ Planned |
| 19 | Portfolio / product polish | ⏳ Planned |

---

# Next — Milestone 11: Behaviour & Route Intelligence

Milestone 11 moves SeaGuard from isolated movement anomalies toward longer-term behaviour understanding.

Planned areas include:

- Vessel behaviour profiles
- Expected operating areas
- Route/corridor learning
- Route-deviation detection
- Loitering detection
- Unexpected stopping
- Abnormal rendezvous behaviour
- Behaviour-risk explanations
- Stronger geographic context for vessel behaviour

The goal is to answer not only:

> **“Is this AIS observation unusual?”**

but increasingly:

> **“Is this vessel behaving differently from how this vessel, vessel class, or route normally behaves?”**

---

# Future Work

Later milestones are planned to add:

- Persistent/versioned ML model artifacts
- Controlled model retraining
- Vessel-class-aware models
- Ports and anchorages
- Shipping lanes
- Restricted zones
- Geofences
- Investigation cases
- Analyst notes
- Authentication
- Role-based access control
- WebSockets or Server-Sent Events
- Production metrics
- Structured logging
- Monitoring
- Cloud deployment
- CI/CD
- Final demo and portfolio polish
- Replaceable real AIS-provider adapters

A commercial real-time AIS provider is **not currently connected**.

The existing replay simulator is intentionally used for development and demonstration without representing historical data as a genuine live commercial feed.

---

# Disclaimer

SeaGuard AI is currently a development, research, and portfolio project.

Its anomaly scores, hybrid investigation priorities, and CPA/TCPA assessments are intended for software engineering, experimentation, and decision-support research.

They must not be interpreted as:

- Proof of wrongdoing
- Probability that a vessel is dangerous
- An official navigational warning
- A COLREGS determination
- A substitute for certified maritime navigation or safety systems

---

# Project Goal

SeaGuard is being developed as an end-to-end maritime intelligence system:

```text
AIS data
   ↓
Reliable ingestion
   ↓
Trajectory intelligence
   ↓
Rules + ML
   ↓
Hybrid investigation priority
   ↓
Collision intelligence
   ↓
Persistent operational API
   ↓
Current + Historical analyst dashboard
   ↓
Behaviour & Route Intelligence
```

The project is intended to demonstrate how **software engineering, geospatial data, machine learning, explainable analytics, and maritime domain logic** can be combined into one coherent operational platform.
