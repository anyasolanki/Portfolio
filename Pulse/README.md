# Pulse — Streaming Attention Analytics

Pulse is a local full-stack prototype for finding Hacker News stories whose attention is accelerating and inspecting the evidence behind each signal.

**[Open the interactive demo](https://pulse-attention-radar.vercel.app) · [Full source and local setup](https://github.com/anyasolanki/Pulse)**

The public demo runs on Vercel Hobby and uses a labeled, frozen snapshot from September 8, 2026: 102 stories, interactive investigations, charts, detector explanations, and original observations. It works without a local backend. Live collection, predictions, and watchlists remain local-app features.

## What I built

- **Streaming pipeline:** Python polls Hacker News observations into Kafka; Flink aggregates event-time minute windows, and ClickHouse preserves raw observations and windowed history.
- **Explainable analytics:** five-, thirty-, and sixty-minute score/comment changes, plus a detector comparing recent five-minute growth with the preceding fifteen-minute baseline. Results retain rates, sampling quality, and endpoint evidence.
- **Investigation experience:** a FastAPI backend and React/TypeScript interface provide a refreshing Radar, story charts, detector explanations, and original observations. Collection gaps remain visible.
- **Prediction record:** PostgreSQL stores immutable YES/NO 24-hour calls with confidence, resolves outcomes from archived observations, and reports accuracy for resolved calls. Insufficient coverage produces an unverifiable result.
- **Watchlist and reference context:** browser-scoped saved stories and on-demand Wikipedia reference information.
- **Recovery and correctness:** checkpoint/savepoint support, duplicate-event handling, stale-data checks, and tests for missing history and sampling gaps.

## Architecture

```mermaid
flowchart LR
    HN[Hacker News API] --> PY[Python collector]
    PY --> K[Kafka]
    K --> CH[ClickHouse raw observations]
    K --> F[Flink event-time windows]
    F --> KW[Kafka window results]
    KW --> CH
    CH --> API[FastAPI analytics API]
    PG[PostgreSQL calls and watchlist] <--> API
    API <--> UI[React / TypeScript dashboard]
```

**Stack:** Python, Apache Kafka, Apache Flink SQL, ClickHouse, PostgreSQL, FastAPI, React, TypeScript, Docker Compose.

## Runnable code sample

This folder contains a focused snapshot of the core analytics from [Pulse commit `2ba8612`](https://github.com/anyasolanki/Pulse/tree/2ba861267a98f04a971f0d42d9208d76a5f340a4). It runs without Docker, API credentials, or third-party Python packages.

- [`analytics/attention.py`](analytics/attention.py): deduplicated snapshot deltas and freshness/sampling checks.
- [`analytics/detector.py`](analytics/detector.py): acceleration rules, ranked results, and numeric evidence.
- [`tests/test_attention.py`](tests/test_attention.py) and [`tests/test_detector.py`](tests/test_detector.py): deterministic fixtures covering boundaries, duplicates, future observations, stale data, sparse sampling, and detection decisions.

From the root of this portfolio repository, with Python 3.9+:

```sh
cd Pulse
python3 -m unittest discover -s tests -v
```

The full application, ingestion services, database schemas, and deployment configuration live in the dedicated repository. This sample is a snapshot, not a second application to maintain.

## Validation and scope

The project's recorded local verification includes event-time/raw-history comparisons, duplicate replay checks, and savepoint restoration. Earlier frontend verification recorded a passing production build and working investigation routes. These are development checks, not production availability or scale benchmarks.

Pulse samples a bounded set of Hacker News stories. Detector thresholds are provisional heuristics; they do not establish predictive accuracy or internet-wide trend detection. Prediction outcomes refer to future inclusion in Pulse's own HN detector rankings. Identity is browser-local, with no accounts or cross-device sync. Reddit collection remains gated pending approval; cross-source topic matching and a public live backend are not implemented.

## Resume bullets

- Built a streaming analytics pipeline using Python, Kafka, Flink, and ClickHouse to track Hacker News attention, preserve observation history, and detect accelerating stories with explainable evidence.
- Developed a FastAPI and React/TypeScript investigation dashboard with growth charts, data-quality checks, and PostgreSQL-backed prediction tracking and watchlists.
