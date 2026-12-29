# Harish Narayanan

Systems, AI-workflow, simulation, and signal-processing engineer building deterministic, testable Python/TypeScript software.

## How I Report Results
- **Locked test sets with recorded hashes:** Evaluation manifests are hashed (`sha256`) before running and evaluated once; any data used for tuning becomes `DEV`.
- **Honest intervals:** Proportions are reported with 95% Wilson score intervals, event rates with exact Poisson intervals, and continuous metrics with bootstrap CIs.
- **Explicit honesty labels:** Pure simulations, synthetic datasets, and scripted-policy runs are labelled `simulated`, `synthetic`, or `scripted policy, no LLM` — never claimed as hardware or clinical validation.
- **Negative results reported:** Operating-point collapses, approximation errors, and failed hypotheses are reported alongside passing metrics.

---

## Projects by Track

### AI & LLM Tools
- **[python-ai-agent-workflow](https://github.com/harishnarayanaan-prog/python-ai-agent-workflow)** — Explicit state-graph workflow engine with guardrails, checkpoints, and approval gates; `42` pre-registered seeded scenarios + `100` randomly composed scenarios (`0` safety violations, `0` duplicate side effects) (*scripted policy, no LLM*).
- **[agent-framework-from-scratch](https://github.com/harishnarayanaan-prog/agent-framework-from-scratch)** — Typed Python agent framework built from scratch without external agent libraries; `51 passed, 1 skipped` (*scripted policy, no LLM*).
- **[ai-document-assistant](https://github.com/harishnarayanaan-prog/ai-document-assistant)** — Offline-first RAG web app with FastAPI, NumPy cosine store, and React UI; `Hit@1=0.7500, Hit@3=1.0000, MRR=0.8542` on Easy (4 docs, 8 queries) (*offline `HashingEmbeddingProvider`*).
- **[codebase-qa-rag-agent](https://github.com/harishnarayanaan-prog/codebase-qa-rag-agent)** — Offline, read-only codebase QA tool combining Python AST chunking, BM25, and TF-IDF cosine retrieval (*offline, no LLM by default*).
- **[support-ticket-nlp-llm-pipeline](https://github.com/harishnarayanaan-prog/support-ticket-nlp-llm-pipeline)** — Offline-first NLP ticket classification, PII redaction, and routing pipeline; `0.5907` macro-F1 on Hard Set Final (84 tickets) (*100% synthetic*).

### Software & Backend
- **[realtime-ai-workspace-fastapi-react](https://github.com/harishnarayanaan-prog/realtime-ai-workspace-fastapi-react)** — Collaborative document workspace built with FastAPI, SQLAlchemy 2.x, React, TypeScript, WebSockets, and OT.
- **[workflow-automation-platform](https://github.com/harishnarayanaan-prog/workflow-automation-platform)** — Self-hosted, offline-capable workflow automation engine (FastAPI, Pydantic v2, SQLite, Typer, React).
- **[sustainable-opportunity-tracker](https://github.com/harishnarayanaan-prog/sustainable-opportunity-tracker)** — Local-first, 100% offline full-stack tracker for grants, fellowships, and internships (FastAPI + SQLite).

### QA & Testing
- **[rest-api-qa-automation-suite](https://github.com/harishnarayanaan-prog/rest-api-qa-automation-suite)** — FastAPI/SQLite Orders SUT (`24` seeded defects) and typed `httpx`/`pytest`/`hypothesis` suite (`269` tests); `91.67%` (`110/120`, Wilson `[0.8534, 0.9541]`) held-out mutation score (*demo SUT*).

### Embedded / IoT & Signal Processing
- **[c-packet-codec](https://github.com/harishnarayanaan-prog/c-packet-codec)** — Portable C99 telemetry packet codec (CRC-32, streaming resync, MTU fragmentation, SPSC ring buffer, Q15 biquad, cooperative scheduler) with zero dynamic allocation; `100,000` random packets cross-checked against Python, `1,000,000+` fuzz bytes, `2.2631 LSB` max Q15 error vs float64 (*host-only*).
- **[wireless-link-simulator](https://github.com/harishnarayanaan-prog/wireless-link-simulator)** — Pure NumPy/SciPy digital link simulator and RF link-budget CLI; `42 / 45` (`93.3%`) exact-formula BER points inside 95% Wilson CI (*simulated*).
- **[smart-wearable-sensor-monitor](https://github.com/harishnarayanaan-prog/smart-wearable-sensor-monitor)** — Software-only wearable telemetry, DSP, and fall-detection pipeline; `v4` multi-sensor fusion achieves `0.9933` sensitivity (`[0.9632, 0.9988]`) at `0.0000/h` FA (`[0.0000, 0.0184]`) on locked TEST v5 (`150` falls / `200.0` normal hours) (*simulated; synthetic data*).
- **[imu-human-activity-recognition-ml](https://github.com/harishnarayanaan-prog/imu-human-activity-recognition-ml)** — Subject-disjoint time-series ML pipeline on UCI HAR IMU recordings; `77` tests passed.
- **[esp32-imu-ble-posture-tracker](https://github.com/harishnarayanaan-prog/esp32-imu-ble-posture-tracker)** — Thoracic posture monitor combining C++ firmware, 50 Hz physics simulator, and BLE GATT protocol; `111` Python tests passed, host C++ BLE vectors verified (*simulated/host*).
- **[ESP32-Smart-Door-Digital-Twin](https://github.com/harishnarayanaan-prog/ESP32-Smart-Door-Digital-Twin)** — Interactive Three.js smart-home security digital twin with procedural geometry (*software-only*).
- **[geopulseX-sih2026](https://github.com/harishnarayanaan-prog/geopulseX-sih2026)** — Underground coal-mine subsidence monitoring and early-warning sensor network design (SIH 2026).

### Data Engineering
- **[grants-data-scraping-quality-pipeline](https://github.com/harishnarayanaan-prog/grants-data-scraping-quality-pipeline)** — Reproducible, fixture-based ETL pipeline with deduplication and quality checks; `59 passed, 94% coverage`, held-out F1 `1.0000` on easy baseline (*100% fixture-based, synthetic*).

### Simulation & Control
- **[agv-router-mathmode](https://github.com/harishnarayanaan-prog/agv-router-mathmode)** — Turn-, speed-, and energy-aware multi-AGV routing planner and 3D demo (*simulated*).
- **[agv-router-explorer](https://github.com/harishnarayanaan-prog/agv-router-explorer)** — Static explainer, benchmark suite, and honest claims documentation for multi-AGV routing (*simulated*).
- **[agv-split-compute-controller](https://github.com/harishnarayanaan-prog/agv-split-compute-controller)** — Split-compute 4WD green-line AGV controller (Pi 4 OpenCV + Arduino Uno + browser simulator).
- **[computing-aware-sustainable-cooling](https://github.com/harishnarayanaan-prog/computing-aware-sustainable-cooling)** — Offline deterministic simulator for AI workload scheduling, DVFS, and cooling control (*simulated; illustrative parameters*).
- **[intellimotor-digital-twin](https://github.com/harishnarayanaan-prog/intellimotor-digital-twin)** — 3-phase induction motor digital twin with 6 fault modes, FastAPI WebSockets, and ML baseline (*simulated*).
- **[motor-digital-twin](https://github.com/harishnarayanaan-prog/motor-digital-twin)** — Interactive 3-phase induction motor digital twin with Three.js 3D visualization and fault analytics (*software-only*).
- **[mine-safety-monitoring-system](https://github.com/harishnarayanaan-prog/mine-safety-monitoring-system)** — Underground mine safety monitoring 3D digital twin and virtual IoT ventilation simulator (*100% software-only*).
