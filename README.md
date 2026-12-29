# KassaPro — End-to-End Power BI & DAX Case Study

[![Status](https://img.shields.io/badge/status-in%20progress-f59e0b)](#progress)
[![Tool](https://img.shields.io/badge/Power%20BI-Desktop-f2c811)](#tech-stack)
[![Target](https://img.shields.io/badge/prep-PL--300%20%7C%20BI%20Internship-2563eb)](#overview)

End-to-end subscription analytics case study built to practice **Power Query**, **Star Schema modeling**, **DAX**, and **executive hypothesis testing** for Junior Data / BI Analyst internships and **PL-300** readiness.

## Overview

**KassaPro** is a synthetic B2B SaaS / POS & accounting subscription business in Azerbaijan serving SMBs (retail, cafes, pharmacies, clinics) from **Jan 2025 to Nov 2026** (reporting cutoff: **30 Nov 2026**). In March 2026, marketing spend increased alongside a promotional discount campaign. Revenue is growing, yet finance leadership lacks visibility into unit economics, support drag, and true profitability.

The goal of this repository is not just building visuals, but **auditing dirty data, documenting modeling trade-offs, and stress-testing leadership claims** before recommending 2027 budget allocations.

## Hypotheses Under Audit

| ID | Stakeholder | Claim to Validate | Verdict |
| :--- | :--- | :--- | :--- |
| **H1** | Marketing | Paid Ads is the strongest channel by volume & revenue; double 2027 budget. | *Pending* |
| **H2** | Sales | Premium is the most profitable plan; push all acquisition there. | *Pending* |
| **H3** | Support | Support quality improved in 2026 based on average CSAT. | *Pending* |
| **H4** | CEO | The March 2026 discount campaign drove record revenue success. | *Pending* |

## Dataset & Business Rules

Four UTF-8 CSV files (`data/`):

- `Customers.csv` — company profile, city, industry, acquisition channel, signup date, employees, one-time CAC (AZN).
- `Plans.csv` — tariff tiers, monthly price, per-customer-month infra cost (AZN), seat limits.
- `Payments.csv` — monthly invoices, active plan, discount %, status (`Paid`, `Failed`, `Refunded`).
- `Support_Tickets.csv` — ticket lifecycle, category, priority, handling hours, CSAT (1–5).

Core definitions:
- **Revenue:** `Paid` and non-`Refunded` invoices only.
- **Active customer (monthly):** ≥ 1 successful payment in that month.
- **Churn:** no successful payments in **Oct–Nov 2026**.
- **Support cost:** `HandlingHours × 18 AZN`.
- **Gross margin:** `Revenue - Infra Cost - Support Cost` (CAC evaluated separately).

## Tech Stack

- **Power Query:** profiling, key uniqueness checks, casing/whitespace normalization, data-type & date sanity audits, null handling.
- **Data Modeling:** Star Schema, dedicated Date table (proper month sorting & time intelligence), grain/relationship decisions, multi-fact analysis strategy.
- **DAX:** segmentation columns (`SWITCH`/`IF`), `CALCULATE`, `DIVIDE`, filter-context shares (`ALL`/`ALLSELECTED`), MoM/YTD/YoY, monthly churn, revenue bridge, cohort retention.
- **Power BI Desktop:** 2-page executive + hypothesis report, `fx` conditional formatting, drill-through, custom tooltip.

## Repository Structure

```text
kassapro-powerbi-case-study/
├── README.md
├── .gitignore
├── data/
├── docs/
│   ├── data_quality_log.md
│   ├── modeling_notes.md
│   └── hypotheses_summary.md
├── dax/
│   ├── calculated_columns.dax
│   └── measures.dax
├── powerbi/
│   └── KassaPro_Analysis.pbix
└── screenshots/
