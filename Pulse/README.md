# Pulse — Real-Time Attention Detection

Pulse is an in-progress data engineering project that tracks Hacker News stories and identifies accelerating attention using an explainable, evidence-backed detector.

**[View the Pulse repository →](https://github.com/anyasolanki/Pulse)**

## Built so far

- Python ingestion of real Hacker News story observations into Apache Kafka.
- Apache Flink event-time aggregation, with persistent checkpoints and verified savepoint restoration.
- ClickHouse storage for raw observation history and windowed analytics.
- Five-, thirty-, and sixty-minute net score/comment changes with freshness and sampling-gap checks.
- A detector comparing recent growth with a preceding baseline, returning ranked candidates and their evidence.
- Forty-one unit tests covering ingestion, attention calculations, detection rules, and reports, plus live pipeline/replay verification.

## Stack

Python · Apache Kafka · Apache Flink · ClickHouse · Docker Compose

## Current scope

The project currently analyzes a bounded Hacker News sample. It does not yet claim internet-wide trend detection or predictive accuracy. Additional sources, an API, and a frontend are planned.

Implementation, setup instructions, detector rules, and verification notes are maintained in the [dedicated Pulse repository](https://github.com/anyasolanki/Pulse).
