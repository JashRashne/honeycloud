# HoneyCloud

> Cloud Honeypot & Threat Analysis Platform

[![CI](https://github.com/JashRashne/honeycloud/actions/workflows/ci.yml/badge.svg)](https://github.com/JashRashne/honeycloud/actions)
[![PyPI version](https://badge.fury.io/py/honeycloud.svg)](https://pypi.org/project/honeycloud/)
![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)
![Docker](https://img.shields.io/badge/docker-ready-blue.svg)
![React](https://img.shields.io/badge/frontend-React%20%7C%20TypeScript-61dafb.svg)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

HoneyCloud is a honeypot and threat-analysis platform that deploys Cowrie-based SSH decoys, captures attack activity, enriches events with MITRE ATT&CK context, and performs anomaly-based threat scoring.

---

## Implemented Today

The current release contains a fully functional prototype stack spanning deception, real-time log ingestion, machine learning inference, a unified CLI, a FastAPI backend, and an interactive React dashboard:

- **Cowrie SSH Honeypot Deployment**: Deploy real SSH deception containers via Docker (`honeycloud deploy`) or run animated simulation without Docker (`honeycloud deploy --mock`). On Linux hosts, containers run with `--network none` to eliminate outbound network egress and prevent attacker pivoting.
- **Attack Event Monitoring**: Replay captured attack sessions or stream live connections and executed commands directly from the container (`honeycloud monitor`, `honeycloud monitor --live`).
- **MITRE ATT&CK Enrichment**: Automated mapping of incoming authentication attempts and over 28 shell execution commands to MITRE ATT&CK techniques (such as `T1110.001` Brute Force, `T1021.004` Remote Services: SSH, `T1083` File Discovery, `T1003.008` Credential Dumping, and `T1105` Ingress Tool Transfer).
- **Multi-Model Threat Scoring Engine**: Evaluates 26 flow-level behavioural metrics using an `Isolation Forest` for anomaly detection, an `XGBoost` + `Random Forest` ensemble for attack classification (11 threat categories), and a `Bi-LSTM` sequence model (executed via ONNX Runtime) for next-move prediction.
- **Application Services & Dashboard**:
  - `honeycloud serve`: FastAPI REST API service (`api/main.py`) providing endpoints for sessions, metrics, live WebSocket feeds, and database export.
  - `honeycloud collect`: Background daemon (`honeycloud/collector.py`) tailing Cowrie logs, scoring events, and persisting enriched telemetry into PostgreSQL.
  - **Frontend Dashboard**: React 19 + TypeScript + Vite web interface (`frontend/`) featuring an interactive attack map, session kill chain viewer, and IP investigation console.

---

## Current Architecture

```
CLI (`honeycloud`) / React Frontend (Vite + TypeScript)
                         │
                         ▼
           FastAPI Backend & Core Application
           (REST APIs, Collector, Log Streaming)
                         │
      ┌──────────────────┼──────────────────┐
      ▼                  ▼                  ▼
Cowrie SSH Decoy    Event Monitor      Threat Scoring Engine
(Docker Container,  (cowrie.json,      (26 Flow Features)
 --network none)    MITRE ATT&CK)           │
                                            ├── Isolation Forest (Anomaly)
                                            ├── XGBoost + RF (Classification)
                                            └── Bi-LSTM ONNX (Next-Move)
```

---

## Quickstart

### Installation

Install via PyPI:

```bash
pip install honeycloud
```

Or install from source for development:

```bash
git clone https://github.com/JashRashne/honeycloud.git
cd honeycloud
pip install -e ".[dev]"
```

---

## CLI Commands

### `honeycloud deploy`

Deploys a Cowrie SSH honeypot decoy. Supports two modes:

```bash
honeycloud deploy --mock          # Simulated deploy — no Docker required
honeycloud deploy                 # Real Cowrie honeypot via Docker (default port 2222)
honeycloud deploy --port 8022     # Real Cowrie honeypot on a custom port
```

**Mock mode** — simulates the honeypot configuration and activation pipeline without requiring Docker:

![mock-deploy-start](https://res.cloudinary.com/dgbgxtsrl/image/upload/v1773292148/Screenshot_2026-03-12_at_9.35.44_AM_vldnt5.png)

![mock-deploy-active](https://res.cloudinary.com/dgbgxtsrl/image/upload/v1773292147/Screenshot_2026-03-12_at_9.36.09_AM_tgl7ml.png)

**Real Docker deploy** — pulls `cowrie/cowrie:latest` and runs the decoy container with volume-mapped log captures. On Linux, `--network none` is applied to isolate the container and eliminate outbound network egress:

![docker-deploy-1](https://res.cloudinary.com/dgbgxtsrl/image/upload/v1773292151/Screenshot_2026-03-12_at_9.47.25_AM_s3dkrg.png)

![docker-deploy-2](https://res.cloudinary.com/dgbgxtsrl/image/upload/v1773292150/Screenshot_2026-03-12_at_9.47.35_AM_1_zftafa.png)

![docker-deploy-3](https://res.cloudinary.com/dgbgxtsrl/image/upload/v1773292151/Screenshot_2026-03-12_at_9.47.47_AM_ismm62.png)

---

### `honeycloud monitor`

Streams incoming honeypot events with severity ratings, source IP addresses, credential attempts, and MITRE ATT&CK technique tags.

```bash
honeycloud monitor               # Replay captured attack sessions (or built-in sample fallback)
honeycloud monitor --live        # Stream live container logs in real time (Ctrl+C to stop)
```

![monitor-sample](https://res.cloudinary.com/dgbgxtsrl/image/upload/v1773292148/Screenshot_2026-03-12_at_9.36.54_AM_ucioft.png)

![monitor-live](https://res.cloudinary.com/dgbgxtsrl/image/upload/v1773292148/Screenshot_2026-03-12_at_9.37.33_AM_mvtoom.png)

---

### `honeycloud score <ip>`

Profiles an IP address by extracting 26 network and flow-level behavioural features (including packet counts, port buckets, TTL, byte ratios, and TCP flags). Scores threat likelihood through an `Isolation Forest`, classifies attack category via `XGBoost` + `Random Forest`, predicts subsequent vectors using `Bi-LSTM` (ONNX), and checks a local reference table of known scanning infrastructure (e.g. Shodan/Censys scanners and Tor exit nodes) with private IP dampening.

```bash
honeycloud score 45.33.32.156    # Known scanner infrastructure → HIGH / CRITICAL
honeycloud score 192.168.1.1     # Private / RFC 1918 address   → LOW
```

![score-critical](https://res.cloudinary.com/dgbgxtsrl/image/upload/v1773292146/Screenshot_2026-03-12_at_9.37.58_AM_tvy0nf.png)

![score-low](https://res.cloudinary.com/dgbgxtsrl/image/upload/v1773292149/Screenshot_2026-03-12_at_9.38.20_AM_sywqtt.png)

---

### `honeycloud serve` & `honeycloud collect`

```bash
honeycloud serve --host 0.0.0.0 --port 8000   # Launch FastAPI REST backend
honeycloud collect --dry-run                  # Tail cowrie.json and score events
```

---

## Testing & Continuous Integration

The automated test suite contains 39 tests covering CLI commands, feature vector generation, threat labeling thresholds, ML model inference, and MITRE ATT&CK mappings. Tests run deterministically without requiring a live database or Docker daemon.

```bash
pip install -e ".[dev]"
pytest tests/ -v
honeycloud --version
honeycloud --help
```

![pytest-local](https://res.cloudinary.com/dgbgxtsrl/image/upload/v1773292150/Screenshot_2026-03-12_at_9.41.31_AM_mhvkya.png)

![github-actions-ci](https://res.cloudinary.com/dgbgxtsrl/image/upload/v1773292446/Screenshot_2026-03-12_at_10.43.57_AM_drxwgx.png)

### CI Pipeline

GitHub Actions runs automated checks on every push and pull request:
1. **Python CI (`test`)**: Tests across supported Python versions (3.10 and 3.11), verifies dependencies with `pip install -e ".[dev]"`, executes pytest, and validates CLI entry points.
2. **Frontend CI (`frontend`)**: Sets up Node.js 20, installs dependencies with `npm ci`, and verifies production build bundling with `npm run build`.

---

## Architecture Roadmap

> [!NOTE]
> The architectural diagrams and service descriptions below represent the planned scale-out architecture and research roadmap. Distributed streaming queues (Kafka), stream processors (Flink), additional decoy services (SMB/FTP, HTTP, DB), deep-learning anomaly transformers, graph neural networks (GAT), automated active defense engines, and external threat-sharing APIs (MISP, VirusTotal, AlienVault) are roadmap objectives for future releases.

![architecture](https://res.cloudinary.com/dgbgxtsrl/image/upload/v1773778513/PHOTO-2026-03-18-01-45-01_idpjwz.jpg)

### Planned Scale-Out Layers

- **Layer 01 — Deception Grid**: Multi-protocol decoy matrix spanning SSH (Cowrie), SMB/FTP (Dionaea), HTTP, and Database lures to capture diverse attack vectors into structured JSON event streams.
- **Layer 02 — Distributed Stream Intelligence**: Event queues (Apache Kafka) feeding stream processing engines (Apache Flink) for geo-tagging, event normalization, session aggregation, and feature extraction before ML scoring.
- **Layer 03 — Response & Threat Sharing**: Automated mitigation pipelines to dynamically update firewall rules, trigger SIEM alerts, record telemetry in PostgreSQL/Redis/S3, export IOCs to threat feeds (MISP, VirusTotal, AlienVault OTX), and stream live metrics to Grafana.

### Planned ML Pipeline

![ml-pipeline](https://res.cloudinary.com/dgbgxtsrl/image/upload/v1773338531/PHOTO-2026-03-12-23-31-05_rkz8aw.jpg)

The target machine learning pipeline incorporates:
- **Feature Extraction**: Real-time extraction of flow-level behavioural metrics from session streams.
- **Layer 1 (Detection)**: Ensemble of Isolation Forest and Anomaly Transformer for anomaly thresholding. *(Isolation Forest implemented today; Anomaly Transformer planned).*
- **Layer 2 (Classification)**: Multi-class attack categorization and MITRE ATT&CK mapping. *(XGBoost + Random Forest ensemble implemented today).*
- **Layer 3 (Prediction & Clustering)**: Sequence forecasting for next attack steps and Graph Attention Networks (GAT) for campaign clustering. *(Bi-LSTM ONNX sequence forecasting implemented today; GAT planned).*
- **Layer X (Output)**: Standardized Threat Intel Object ready for automated STIX/TAXII export.

---

## Planned Evaluation

The target ML pipeline models are designed for benchmark training and evaluation on large-scale public honeypot datasets:

1. **CIC-Honeynet** — T-Pot capture across 20+ honeypot profiles.
2. **Hornet-40** — NetFlow corpus spanning 8 global cities over 40 days (Valeros, 2021).
3. **Dionaea/AWS** — 451k+ protocol-level attack interaction records.
4. **AWS Geo Honeypot** — Geo-tagged distributed attack corpus.

---

## License

This project is licensed under the [MIT License](LICENSE).
