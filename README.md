# GlowPipe — Real-Time Streaming Layer

**GlowPipe** is a team graduation project for the ITI Data Engineering track (2025–2026): an end-to-end batch + streaming pipeline for skincare product recommendations, built collaboratively by a team of ITI trainees.

This repository contains **my individual contribution** to that project: the real-time streaming layer (Kafka → Spark Structured Streaming → PostgreSQL → Grafana).

📎 Full team project (batch layer, ML models, dbt, orchestration): [GlowPipe](https://github.com/NouranMohamed07/GlowPipe) — built by [Noran Mohamed](https://github.com/NouranMohamed07) and team.

## What I Built

Within the broader GlowPipe pipeline, I was responsible for the streaming layer end-to-end: ingestion, stream processing, storage, and real-time observability.

## Architecture

![Architecture Diagram](assets/architecture_diagram.jpg)

- **Kafka**: Multi-producer setup publishing to 3 topics — live user events, ingredient safety checks, and simulated traffic.
- **Spark Structured Streaming**: A single streaming job running 7 parallel queries, answering 5 distinct business questions in real time (trending products, formulation safety, conversion funnels, pricing sensitivity, ingredient toxicity signals).
- **PostgreSQL**: 7 indexed tables optimized for low-latency dashboard queries against streaming output.
- **Grafana**: A 15-panel real-time dashboard (10s refresh) covering KPIs, tables, time series, and distribution views across all 5 business questions.

<details>
<summary>Proof: 7 streaming queries running concurrently</summary>

![Streaming queries log](assets/streaming_queries_log.png)

</details>

<details>
<summary>Proof: PostgreSQL tables populated by the stream</summary>

![PostgreSQL tables](assets/postgres_tables.png)

</details>

## Business Questions Answered

| # | Question | Panels |
|---|----------|--------|
| Q1 | What products are trending right now? | Trend index table, event velocity chart |
| Q2 | Where are formulation safety issues emerging? | Anomaly table, safety index by cohort |
| Q3 | Where is the conversion funnel breaking down? | Funnel table, cohort conversion streams |
| Q4 | How is pricing affecting abandonment? | Margin stress gauge, price deviation chart |
| Q5 | Are any ingredients showing toxicity signal spikes? | Spike table, concern signal projections |

## Repo Structure

```
kafka/
  producer.py
  consumer.py
  producers/
    ingredient_alert_producer.py
    safety_checker_producer.py
    simulator.py
    user_events_producer.py
spark_streaming/
  stream_job.py
postgres/
  init.sql
grafana/
  provisioning/
    datasources/datasource.yml
    dashboards/dashboard.yml
  dashboards/
    glowpipe_dashboard.json
docker-compose-streaming-only.yml
```

## Tech Stack

Kafka · Spark Structured Streaming · PostgreSQL · Grafana · Docker · Python

## Running Locally

```bash
docker-compose -f docker-compose-streaming-only.yml up -d
```

This spins up Kafka, Spark, PostgreSQL, and Grafana for the streaming layer in isolation. Once running, start the producers:

```bash
python kafka/producers/simulator.py
python kafka/producers/user_events_producer.py
python kafka/producers/safety_checker_producer.py
python kafka/producers/ingredient_alert_producer.py
```

Grafana dashboard available at `localhost:3000` (default creds: `admin` / `admin`).

## Dashboard Preview

![Dashboard — top panels](assets/dashboard_top.png)
![Dashboard — bottom panels](assets/dashboard_bottom.png)

## Acknowledgments

Built as part of a team graduation project at ITI. Credit to the full GlowPipe team for the batch layer, ML models, and orchestration this streaming layer integrates with.
