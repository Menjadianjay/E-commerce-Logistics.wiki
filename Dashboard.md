# E-commerce Logistics: Late Delivery Analysis

Where do late deliveries come from, what do they cost in review scores, and which sellers are behind them? This project answers those questions on the public Olist dataset and puts the answers in front of the director in one dashboard. Everything runs as a daily pipeline from raw files to the report.

**[Open the dashboard](https://datastudio.google.com/reporting/4143b3f7-3601-463b-a22c-dc2fd8b1b891)**

## How it works

```mermaid
flowchart LR
    A[Raw CSV files] --> B[BigQuery raw tables]
    B --> C[dbt models and tests]
    C --> D[Looker Studio dashboard]
    E[Airflow daily DAG] -.runs.-> B
    E -.runs.-> C
```

Airflow runs three tasks in order: load, `dbt run`, `dbt test`. If a test fails, the DAG fails and an alert is written.

## Key results

| Question | Answer |
|---|---|
| How many orders are late? | 6.69% (6,547 of 97,811) |
| Which sellers cause the late deliveries? | 98 of 627 qualifying sellers (15.6%) cause the first 50% of late orders |
| Where are delays worst? | The Northeast, up to about 21% in Alagoas. The South and Southeast are lowest, about 4% |
| What do late orders cost? | Average review score 2.27 vs 4.29 for on-time orders, a gap of 2.02 points |
| How early does it hurt? | From 1 day late, and it is steepest in the first week |
| How fast is the pipeline? | Load, build and test in about 2.5 minutes |

## Pages

| Page | What it covers |
|---|---|
| [[Data and Setup]] | Raw tables, environment variables, how to run the project |
| [[dbt Models]] | Staging, intermediate and marts layers, and the tests |
| [[Metric Definitions]] | Late rate, average days late, how orders are counted |
| [[Seller Scorecard]] | Which sellers drive late deliveries |
| [[Region Delay]] | Where in the country delays are worst |
| [[Review Score Gap]] | The cost of late deliveries in review scores |
| [[Airflow Pipeline]] | The DAG, schedule, retries and alert |
| [[Dashboard]] | The Looker Studio report |
| [[Troubleshooting]] | Problems we hit and how they were fixed |

## Quick start

1. Copy `.env.example` to `.env` and fill in the values (see [[Data and Setup]]).
2. Run `airflow dags test ecommerce_pipeline` to load, build and test everything once.
3. Open the dashboard link above.

## Good to know

- Counts are by order and seller, so an order with several sellers counts once for each. This is the same in the seller scorecard, the region model and the dashboard.
- The data is the public Olist dataset (2016 to 2018), so the numbers describe that period only.