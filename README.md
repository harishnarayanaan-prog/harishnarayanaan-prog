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
- **[ai-coding-cli](https://github.com/harishnarayanaan-prog/ai-coding-cli)** — Local offline-first coding CLI with AST+BM25 retrieval, atomic unified-diff applier with SHA-256 backup/undo, and `shell=False` test runner; locked `TEST2` (`60` bugs): `30/30 = 100.0%` (`[0.8865, 1.0000]`) on known classes vs `0/30 = 0.0%` (`[0.0000, 0.1135]`, `30/30` clean abstentions) on brand-new unseen classes (`30/60 = 50.0%` `[0.3773, 0.6227]` overall, `0` tests modified, `0` unsafe actions), and `20/20` (`[0.8389, 1.0000]`) abstention on `CONTROLS2` (*scripted heuristics, no LLM; synthetic bugs*).
- **[ml-serving-and-monitoring](https://github.com/harishnarayanaan-prog/ml-serving-and-monitoring)** — Offline deterministic ML serving, SHA-256 filesystem registry, atomic hot-swap, PSI/KS/chi-square + BH drift monitoring, and shadow/canary rollout with auto-rollback; `412`-stream locked TEST (`74.15%` `[0.6933, 0.7844]` of drift events do not drop accuracy, `68.5/1k` BH false alarms), `100/100` (`[0.9630, 1.0000]`) canary/rollback decisions, `33` tests passed, `85%` coverage (*synthetic data and synthetic drift written by the author*).
- **[python-ai-agent-workflow](https://github.com/harishnarayanaan-prog/python-ai-agent-workflow)** — Explicit state-graph workflow engine with guardrails, checkpoints, and approval gates; `42` seeded + `100` random scenarios (`0` safety violations) and `450`-case 10-family structural corpus: `0/300` (`[0.0000, 0.0126]`) output contamination with structural taint + typed extraction vs `240/300 = 80.0%` (`[0.7511, 0.8413]`) text-detector-only, `75/75` (`[0.9513, 1.0000]`) benign task success, `0` unauthorized actions (*scripted policy, no LLM*).
- **[agent-framework-from-scratch](https://github.com/harishnarayanaan-prog/agent-framework-from-scratch)** — Typed Python agent framework built from scratch without external agent libraries; `51 passed, 1 skipped` (*scripted policy, no LLM*).
- **[ai-document-assistant](https://github.com/harishnarayanaan-prog/ai-document-assistant)** — Offline-first RAG web app with FastAPI, NumPy cosine store, and React UI; locked `final_v4` (30 synthetic queries): Hashing `Hit@1=0.6000 [0.3575, 0.8018]`, `MRR=0.6778 [0.4667, 0.8889]` (15 queries), `AUROC=0.7822` vs Neural `Hit@1=1.0000 [0.7961, 1.0000]`, `MRR=1.0000 [1.0000, 1.0000]` (15 queries; degenerate bootstrap CI on a perfect score), `AUROC=0.9111`.
- **[codebase-qa-rag-agent](https://github.com/harishnarayanaan-prog/codebase-qa-rag-agent)** — Offline, read-only codebase QA tool combining Python AST chunking, BM25, and TF-IDF cosine retrieval (*offline, no LLM by default*).
- **[support-ticket-nlp-llm-pipeline](https://github.com/harishnarayanaan-prog/support-ticket-nlp-llm-pipeline)** — Offline-first NLP ticket classification, PII redaction, and routing pipeline; `0.5907` macro-F1 on Hard Set Final (84 tickets) (*100% synthetic*).

### Software & Backend
- **[realtime-ai-workspace-fastapi-react](https://github.com/harishnarayanaan-prog/realtime-ai-workspace-fastapi-react)** — Collaborative document workspace built with FastAPI, SQLAlchemy 2.x, React, TypeScript, WebSockets, and OT.
- **[workflow-automation-platform](https://github.com/harishnarayanaan-prog/workflow-automation-platform)** — Self-hosted, offline-capable workflow automation engine (FastAPI, Pydantic v2, SQLite, Typer, React).
- **[sustainable-opportunity-tracker](https://github.com/harishnarayanaan-prog/sustainable-opportunity-tracker)** — Local-first, 100% offline full-stack tracker for grants, fellowships, and internships (FastAPI + SQLite).

### QA & Testing
- **[rest-api-qa-automation-suite](https://github.com/harishnarayanaan-prog/rest-api-qa-automation-suite)** — FastAPI/SQLite Orders SUT (`24` seeded defects) and typed `httpx`/`pytest`/`hypothesis` suite (`269` tests); `91.67%` (`110/120`, Wilson `[0.8534, 0.9541]`) held-out mutation score (*demo SUT*).

### Embedded / IoT & Signal Processing
- **[c-packet-codec](https://github.com/harishnarayanaan-prog/c-packet-codec)** — Portable C99 telemetry packet codec with zero dynamic allocation; `100,000` packets cross-checked against Python, `1,000,000` fuzz bytes, `2.2631 LSB` max Q15 error vs float64; verified with `gcc -fanalyzer` (`0` warnings), Windows `VirtualAlloc` guard pages (`0` access violations), and WSL `gcc` ASan+UBSan (`21` unit tests + `100k` packets + `1M` fuzz bytes; `hypothesis` did not run in WSL; `ziglang` UBSan did not complete on Windows) (*host-only*).
- **[wireless-link-simulator](https://github.com/harishnarayanaan-prog/wireless-link-simulator)** — Pure NumPy/SciPy digital link simulator and RF link-budget CLI; 20-seed Wilson calibration `2,231/2,340` (`95.34%`) overall / `1,918/2,020` (`94.95%`) non-degenerate, and `2M`-bit/point rate-1/2 K=7 Viterbi coding gain `2.02 dB` at `10^-3` / `2.77 dB` at `10^-4` (*simulated*).
- **[smart-wearable-sensor-monitor](https://github.com/harishnarayanaan-prog/smart-wearable-sensor-monitor)** — Software-only wearable telemetry, DSP, and fall-detection pipeline; `v4_minimax` fusing simulated wrist IMU, **simulated barometer**, and **simulated chest sensor** achieves `0.8600` sensitivity (`[0.7954, 0.9066]`) at `0.0050/h` FA (`[0.0001, 0.0279]`) vs `v3_budgeted` `0.4350/h` (`[0.3484, 0.5366]`) on locked TEST v7 (`150` falls / `200.0` normal hours across 26 confounders; a false-alarm budget estimated on known confounders can fail on new ones) (*simulated; synthetic data; not a medical device*).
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
