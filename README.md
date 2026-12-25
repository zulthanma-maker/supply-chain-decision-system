# Supply Chain & Operations Decision System

> An end-to-end supply chain analytics, data quality engineering, and decision-support ecosystem built on **100,000+ real-world e-commerce logistics transactions (Olist)** and a controlled inventory ledger.

<!--
Badges (uncomment and customize once your GitHub repository and Stage 4 CI are active):
- Stage: 0 (In Progress)
- Stack: SQL | dbt | Power BI | Python
- Cost: 100% Free & Local
- dbt CI Badge: https://github.com/<YOUR_GITHUB_USERNAME>/supply-chain-decision-system/actions/workflows/dbt_ci.yml/badge.svg
-->

---

## Live Links & Artifacts

| Deliverable | Description | Status | Link |
| :--- | :--- | :--- | :--- |
| **CI Quality Gate** | Automated `dbt build` & `dbt test` via GitHub Actions (PostgreSQL) | Planned (Stage 4) | *Pending Stage 4* |
| **Data Lineage Docs** | Interactive `dbt docs` & data dictionary on GitHub Pages | Planned (Stage 4) | *Pending Stage 4* |
| **Control Tower Demo** | Power BI `.pbip` walkthrough & SQL-to-DAX reconciliation proof | Planned (Stage 5) | *Pending Stage 5* |
| **Disruption Simulator** | Interactive Monte Carlo & ROP web app on Streamlit Cloud | Planned (Stage 6) | *Pending Stage 6* |

---

## 1. Executive Summary & Business Problem

Supply chain and operations teams often face a gap between raw transactional records and trustworthy decisions:
- **Margin leakage** driven by shipping delays, high freight-to-sales ratios, and product returns.
- **Hidden data defects** such as fan-out join duplications, disguised nulls (`"-"`, `"N/A"`, `0`, `-999`), and inverted timestamps (delivery recorded before carrier handoff).
- **Inventory trade-offs** between stockout penalties and excess working capital tied up in safety stock.

This repository addresses those challenges as **one connected system**—from spreadsheet forensics and relational SQL audits to an automated data warehouse, an executive BI control tower, and a live Monte Carlo replenishment simulator.

### Anchored Industry & Academic Standards
The system architecture and KPI definitions are locked to six established standards:
1. **ASCM SCOR Framework** — Supply chain processes (`Plan`, `Source`, `Make`, `Deliver`, `Return`) and standardized KPIs.
2. **roadmap.sh SQL & PostgreSQL** — Relational normalization, indexing, CTEs, window functions, and query plan analysis.
3. **Kimball Group** — Dimensional modeling, strict grain enforcement, surrogate keys, and SCD Type 2.
4. **dbt Labs** — Layered analytics engineering (`staging` -> `intermediate` -> `marts`), automated testing, and data lineage.
5. **Microsoft Learn PL-300** — Semantic modeling, evaluation-context-aware DAX, and Row-Level Security (RLS).
6. **MITx SC0x / SC1x** — ABC-XYZ segmentation, chronological demand forecasting, Reorder Point (ROP), Safety Stock, and risk simulation.

---

## 2. End-to-End System Architecture

```text
[9 Real-World Tables: Olist 100,000+ Orders] + [Controlled Inventory Ledger (Chaos Injection)]
          │
          ▼  (Stages 1–2: SCOR KPI Spec & Spreadsheet Forensics)
          ▼  (Stage 3: PostgreSQL Raw -> Forensic SQL Audit 30+ Queries)
[PostgreSQL Operational Database]
          │
          ▼  (Stage 4 — FLAGSHIP #1: Kimball Star Schema + dbt Core + GitHub Actions CI)
[Tested Analytical Data Marts] ──► Live Data Lineage (GitHub Pages) + CI Quality Badge
          │
          ├──► (Stage 5 — FLAGSHIP #2: Power BI .pbip + DAX + RLS + SQL Audit Report)
          │    Forensic Logistics Bottleneck & Margin Leakage Control Tower
          │
          └──► (Stage 6 — FLAGSHIP #3: Export .parquet -> Python + Monte Carlo + Streamlit)
               Live Interactive Supply Chain Disruption & Replenishment Simulator (Public URL)
```

---

## 3. Repository Structure

```text
supply-chain-decision-system/
├── .github/workflows/dbt_ci.yml       # Automated CI quality gate (PostgreSQL + dbt test)
├── README.md                          # Executive summary, architecture, CI badge & live links
├── 01-kpi-and-spreadsheet-forensics/  # Stages 1–2: SCOR KPI Spec + Auditable Forensics Workbook
├── 02-forensic-sql-audit/             # Stage 3: 30+ Forensic SQL queries (Olist 100k+) & reconciliation
├── 03-dbt-warehouse-quality-gate/     # FLAGSHIP #1: Star Schema, dbt SQL/YAML, tests & lineage docs
├── 04-powerbi-margin-control-tower/   # FLAGSHIP #2: Power BI (.pbip), DAX, RLS, SQL audit & demo
└── 05-disruption-simulator-app/       # FLAGSHIP #3: Python forecasting, Monte Carlo, Parquet & Streamlit
```

---

## 4. Roadmap & System Modules (750 Hours)

### Foundations (Stages 0–3 + Gates 1–2 — 375 Hours)
| Stage | Module | Key Deliverables | Status |
| :--- | :--- | :--- | :--- |
| **Stage 0** *(15h)* | Setup, Git & Quantitative Diagnostics | Repo initialization, CLI workflow, ratio/margin/weighted-average diagnostics | **In Progress** |
| **Stage 1** *(45h)* | Supply Chain Process & KPI Engineering | SCOR mapping (P2P/O2C), MECE issue trees, 9-attribute KPI Dictionary | Planned |
| **Stage 2** *(65h)* | Spreadsheet Forensics & Data Quality | Auditable multi-tab workbook catching Chaos Injection defects + stock reconciliation | Planned |
| **Gate 1** *(15h)* | Spreadsheet & KPI Integrity Audit | Zero-discrepancy formula audit (no hardcoded values) | Planned |
| **Stage 3** *(210h)* | Relational DB & Forensic SQL (100k+ rows) | 30+ SQL audit & analytical queries (anti fan-out, window functions, `EXPLAIN ANALYZE`) | Planned |
| **Gate 2** *(25h)* | Timed SQL Technical Test | 60-minute no-AI SQL assessment on Olist database | Planned |

### Connected Flagship Systems (Stages 4–6 + Gate 3 — 375 Hours)
| Flagship | Module | Core Capabilities | Status |
| :--- | :--- | :--- | :--- |
| **Flagship #1** *(Stage 4, 110h)* | Automated Data Warehouse & Quality Gate | Kimball Star Schema (3 facts, 5 dims), SCD Type 2, `dbt` tests, GitHub Actions CI & Pages | Planned |
| **Flagship #2** *(Stage 5, 125h)* | Forensic Margin & Bottleneck Control Tower | 3-persona Power BI `.pbip` model, Time Intelligence DAX, RLS, 0% SQL-to-DAX variance | Planned |
| **Flagship #3** *(Stage 6, 110h)* | Live Disruption & Replenishment Simulator | ABC-XYZ, chronological backtesting, ROP/Safety Stock, 1,000-run Monte Carlo on Streamlit | Planned |
| **Gate 3** *(30h)* | End-to-End Defense & Portfolio Freeze | Fresh-run reproducibility check, public link verification & 5-minute oral defense | Planned |

---

## 5. Technology Stack (100% Free & Local / Public Tier)

| Layer | Tooling | Stage Introduced |
| :--- | :--- | :--- |
| **Editor & Version Control** | VS Code, Git, GitHub (+ Actions & Pages) | Stage 0 *(CI/Pages in Stage 4)* |
| **Spreadsheet Forensics** | Microsoft Excel / LibreOffice Calc | Stages 0–2 |
| **Database & SQL Engine** | PostgreSQL (local) + DBeaver | Stage 3 |
| **Schema Diagramming** | dbdiagram.io (DBML) | Stage 4 |
| **Analytics Engineering & Testing** | dbt Core (`dbt-postgres`) | Stage 4 |
| **Business Intelligence** | Power BI Desktop (`.pbip` project format) | Stage 5 |
| **Forecasting & Simulation** | Python (`pandas`, `numpy`, `scipy`, `statsmodels`, `plotly`, `pytest`), Parquet | Stage 6 |
| **Live Web Deployment** | Streamlit Community Cloud | Stage 6 |

---

## 6. Data Governance, Quality Gates & Limitations

- **Dirty Data & Chaos Injection:** Pipelines are tested against real-world Olist anomalies alongside controlled ledgers injected with key duplications (fan-out traps), disguised nulls (`"-"`, `"N/A"`, `0`, `-999`), inverted timestamps, and orphan returns/payments.
- **Zero-Discrepancy Reconciliation:** Every aggregation layer (Spreadsheet -> PostgreSQL -> dbt Marts -> Power BI DAX) is reconciled independently against source totals.
- **Honest Scope & Limitations:** The Olist dataset captures Order-to-Cash (orders, deliveries, freight, and reviews) rather than internal warehouse holding costs. In Stage 6, empirical demand volatility and delivery lead-time distributions are extracted from real Olist data, while holding costs and stockout penalties are explicitly separated as transparent, user-adjustable simulation parameters.

---

## 7. Key Findings *(To Be Updated Per Stage)*

> Quantitative findings and business recommendations will be documented here as each stage passes its verification gate.
