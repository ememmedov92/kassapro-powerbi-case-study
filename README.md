# KassaPro | Power BI & DAX Case Study

[![Status: In progress](https://img.shields.io/badge/status-in%20progress-orange)](#status)
[![Power BI](https://img.shields.io/badge/Power%20BI-Desktop-yellow)](#technology-stack)
[![Target](https://img.shields.io/badge/prep-PL--300%20%7C%20BI%20Internship-2563eb)](#overview)

## Status

**In progress.** The repository structure and analysis plan are in place. Source data, model implementation, and evidence-based findings remain to be added and validated.

## Overview

KassaPro is a synthetic B2B SaaS, point-of-sale, and accounting subscription business serving small and medium-sized businesses in Azerbaijan. This case study is designed to practice data quality assessment, Power Query transformations, dimensional modeling, DAX, and evidence-based business analysis.

The analysis will examine subscription revenue, customer activity, plan economics, support operations, and a March 2026 discount campaign. Findings and recommendations will be documented only after they have been validated against the source data and Power BI model.

## Hypotheses

All hypotheses are **Pending** until tested against validated data.

| ID | Business question | Status |
|---|---|---|
| H1 | Is Paid Ads the strongest acquisition channel by customer volume and revenue, and does the evidence support increasing its 2027 budget? | Pending |
| H2 | Is the Premium plan the most profitable plan, and does the evidence support prioritizing its acquisition? | Pending |
| H3 | Did support quality improve in 2026, as measured by comparable customer satisfaction results? | Pending |
| H4 | Did the March 2026 discount campaign contribute to record revenue, after accounting for discounts and relevant comparison periods? | Pending |

## Dataset & Business Rules

The planned dataset consists of four UTF-8 CSV files in `data/`:

| File | Planned contents |
|---|---|
| `Customers.csv` | Customer profile, location, industry, acquisition channel, signup date, employee count, and one-time customer acquisition cost (CAC). |
| `Plans.csv` | Subscription plan tiers, monthly prices, infrastructure costs, and seat limits. |
| `Payments.csv` | Monthly invoices, customer and plan references, discount, and payment status. |
| `Support_Tickets.csv` | Ticket lifecycle, category, priority, handling time, and customer satisfaction (CSAT). |

These source files have not yet been added. Confirm field names, data types, and all applicable rules against the supplied files before implementing the model or reporting results.

Current analysis definitions from the case specification:

- **Revenue:** include successfully paid invoices; exclude failed and refunded invoices.
- **Active customer (monthly):** a customer with at least one successful payment in that month.
- **Churn:** no successful payments during October–November 2026.
- **Support cost:** handling hours multiplied by the specified rate of 18 AZN per hour.
- **Gross margin:** revenue less infrastructure cost and support cost. Evaluate one-time CAC separately.
- **Reporting period:** January 2025 through November 2026, with a reporting cutoff of 30 November 2026.

Reconfirm these definitions and their edge cases against the final dataset before treating them as implemented rules.

## Technology Stack

- **Power Query** for profiling, type and date validation, normalization, null handling, and documented cleaning steps.
- **Power BI data modeling** for a star schema, date dimension, relationship design, and multi-fact analysis.
- **DAX** for documented calculated columns and measures, including business metrics and time-based analysis.
- **Power BI Desktop** for the executive and hypothesis-focused report.

## Repository Structure

```text
.
├── README.md
├── .gitignore
├── data/
├── dax/
│   ├── calculated_columns.dax
│   └── measures.dax
├── docs/
│   ├── data_quality_log.md
│   ├── hypotheses_summary.md
│   └── modeling_notes.md
├── powerbi/
└── screenshots/
```

## Progress

- [x] Establish the repository structure and analysis plan.
- [ ] Add and inventory the source CSV files.
- [ ] Complete and document data quality checks.
- [ ] Build and document the Power BI data model.
- [ ] Implement and validate Stage 3A calculated columns.
- [ ] Implement and validate Stage 3B measures.
- [ ] Test H1–H4 and document evidence and limitations.
- [ ] Complete the report and add reviewed screenshots.

## Author

**Əli Məmmədov** — 1st-year IT / Information Technology (ENG) student at UNEC.
