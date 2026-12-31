# KassaPro | Power BI & DAX Case Study

![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge&logo=checkmarx&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Data_Analysis_Expressions-blue?style=for-the-badge)
![Power Query](https://img.shields.io/badge/Power_Query-ETL-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)

## Status
**Completed.** Source data profiling, Power Query transformations,data modeling, DAX implementation (calculated columns and measures), hypothesis testing (H1–H4), and the final Power BI report are completed and documented.

## Overview
**KassaPro** is a synthetic B2B SaaS, point-of-sale, and accounting subscription business serving small and medium-sized businesses in Azerbaijan. This end-to-end case study demonstrates data quality assessment, Power Query cleaning, star-schema data modeling, DAX analytics, and evidence-based business reporting.

The report analyzes subscription revenue, customer activity and churn, plan economics, support operations, and the impact of the March 2026 discount campaign.

## Hypotheses & Key Findings
All four business hypotheses were tested against the validated Power BI model:

| ID | Business Question | Status | Key Finding / Recommendation |
| :--- | :--- | :--- | :--- |
| **H1** | Is Paid Ads the strongest acquisition channel by customer volume and revenue, and does the evidence support increasing its 2027 budget? | Completed | *[H1 Səhv: Paid Ads hər 1 AZN xərcə ən az qaytarır]* |
| **H2** | Is the Premium plan the most profitable plan, and does the evidence support prioritizing its acquisition? | Completed | *[H2 Səhv: Premium ən az marjalı plandır]* |
| **H3** | Did support quality improve in 2026, as measured by comparable customer satisfaction results? | Completed | *[H3 Səhv: cavab faizi düşüb, həll müddəti uzanıb]* |
| **H4** | Did the March 2026 discount campaign contribute to record revenue, after accounting for discounts and relevant comparison periods? | Completed | *[H4 Qismən: gəlir artıb, amma endirimlə gələnlər daha çox gedir]* |

> Detailed evidence, supporting visuals, and limitations for each hypothesis are documented in [`docs/hypotheses_summary.md`](docs/hypotheses_summary.md).

## Dataset & Business Rules
The analysis is built on four UTF-8 CSV files located in `data/`:

| File | Contents |
| :--- | :--- |
| `Customers.csv` | Customer profile, location, industry, acquisition channel, signup date, employee count, and one-time customer acquisition cost (CAC). |
| `Plans.csv` | Subscription plan tiers, monthly prices, infrastructure costs, and seat limits. |
| `Payments.csv` | Monthly invoices, customer and plan references, discount, and payment status. |
| `Support_Tickets.csv` | Ticket lifecycle, category, priority, handling time, and customer satisfaction (CSAT). |

### Implemented Business Definitions
- **Revenue:** Successfully paid invoices only; failed and refunded invoices are excluded.
- **Active Customer (Monthly):** A customer with at least one successful payment in that month.
- **Churn:** No successful payments during the trailing 90-day / October–November 2026 window.
- **Infrastructure Cost:** Calculated at the invoice row level for paid invoices using each plan's `InfraCostAZN`.
- **Support Cost:** Handling hours multiplied by the specified rate of **18 AZN per hour**.
- **Gross Margin:** Revenue minus infrastructure cost and support cost. One-time CAC is evaluated separately (`Margin / CAC`).
- **Reporting Period:** January 2025 through November 2026 (cutoff: **30 November 2026**).

## Key DAX Metrics Implemented
Implemented in a dedicated `_Measures` table and documented in `dax/`:
- **Revenue & Growth:** `Total Revenue YTD`, `Revenue PY`, `MoM %`, channel revenue share (`ALL` vs `ALLSELECTED`).
- **Costs & Profitability:** `Infra Cost`, `Support Cost by Plan`, `Gross Margin`, `Margin / CAC`.
- **Customer & Support:** Active customers, `Churn %`, `Avg Resolution Days`, `CSAT Response Rate`.

## Technology Stack
- **Power Query:** Profiling, text trimming, date/type validation, null handling, currency suffix cleaning, and documented transformation steps.
- **Power BI Data Modeling:** Star schema design, dedicated `Date` table, relationship management, and multi-fact analysis.
- **DAX:** Calculated columns and measures covering row/filter context, time intelligence, `SUMX`, `CALCULATE`, `RELATED`, `TREATAS`, and `SWITCH(TRUE())` segmentation.
- **Power BI Desktop:** Executive summary and hypothesis-focused interactive dashboard.

## Repository Structure
```text
.
├── README.md
├── .gitignore
├── data/
│   ├── Customers.csv
│   ├── Plans.csv
│   ├── Payments.csv
│   └── Support_Tickets.csv
├── dax/
│   ├── calculated_columns.dax
│   └── measures.dax
├── docs/
│   ├── data_quality_log.md
│   ├── hypotheses_summary.md
│   └── modeling_notes.md
├── powerbi/
└── screenshots/
