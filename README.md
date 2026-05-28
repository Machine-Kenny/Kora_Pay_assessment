# Kora ML Technical Assessment

## Overview

Three-part ML assessment for a payments infrastructure company operating across African markets (NG, KE, GH, UG, TZ).

The system covers daily transaction volume **forecasting** and **anomaly detection** for a panel of 20 merchants across three payment channels (card, mobile money, virtual bank account).

---

## Repository Structure

```
├── part1_exploration.ipynb   — Data exploration, EDA, written summary
├── part2_modelling.ipynb     — Forecasting + anomaly detection models
├── part3_design.ipynb        — Production design document
├── transactions.csv          — Source data: daily merchant-channel volumes
├── merchant_metadata.csv     — Source data: merchant profile and metadata
├── macro_context.csv         — Source data: daily country FX, stress index, holidays
├── requirements.txt          — Python dependencies
└── README.md                 — This file
```

---

## Before Opening the Notebooks

- All notebooks are self-contained and run top-to-bottom. There is no shared state between them.
- All data files are in the same directory as the notebooks. No path changes needed.
- Part 3 is mostly Markdown (design document). Only the setup cell needs to run — no heavy computation.
- The venv in `.venv/` contains all required packages. Select it as the kernel in VS Code.

---

## Data

| File | Rows | Description |
|------|------|-------------|
| `transactions.csv` | ~18,600 | (merchant, date, channel) daily aggregates — 20 merchants × 3 channels × 366 days |
| `merchant_metadata.csv` | 20 | Merchant profile: country, category, tier, activation date |
| `macro_context.csv` | 1,830 | Daily country-level FX rate, market stress index, public holiday flag |

Data covers **2023-10-01 → 2024-09-30** across five African markets.

---

## Setup

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Then open the notebooks in VS Code or Jupyter and select the `.venv` kernel.

---

## Part Summary

### Part 1 — Exploration
Full EDA: schema, quality checks, date gaps, merchant profiles, channel mix, seasonality, macro correlations, holiday effects, outlier detection. Concludes with a written prioritisation rationale.

### Part 2 — Modelling
- **Evaluation metric** defined first: sMAPE (scale-independent, handles cross-merchant comparison)
- **Forecasting**: Ridge regression with calendar + macro features + lag covariates; SARIMA(1,0,1)(1,0,1)[7] as a comparison
- **Anomaly detection**: residual z-score with rolling 28-day adaptive window (K=2.5)
- **Sub-problem 1**: pooled seasonal prior for recently activated merchants (M016, <180 days data)
- **Sub-problem 2**: lag contamination analysis during multi-day anomalies; mitigation strategies
- **Sub-problem 3**: channel-level vs merchant-level tradeoff with numerical comparison
- **Honesty section**: explicit documentation of model failure modes

### Part 3 — Production Design
Batch pipeline design for Spark / Airflow / BigQuery / Vertex AI:
- Scheduled monthly retraining + five out-of-cycle trigger conditions
- Monitoring stack with degradation signals and response playbook
- New merchant onboarding protocol (Bootstrap → Individual → Graduated)
- Week-one deployment checklist
- Explicit deferral list with rationale
