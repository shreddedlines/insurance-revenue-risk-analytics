# Insurance Revenue & Risk Analytics | Power BI

A Business Intelligence solution built with Power BI to evaluate premium inflow, claim outflow, and policy risk exposure — transforming structured insurance transaction data into an optimized analytical model with executive-level KPI reporting.

---

## Business Objectives

- Monitor premium revenue and claim payouts across policy segments
- Track policy activity status (Active vs. Inactive)
- Analyze claim distribution by policy type and age group
- Identify high-risk demographic segments
- Enable interactive filtering for structured, data-driven decision-making

---

## Key Performance Indicators

| Metric | Value |
|---|---|
| Total Premium | 5.98M |
| Total Coverage | 600M+ |
| Total Claim Amount | 16.9M |
| Active Policy Rate | 58% |
| Inactive Policy Rate | 42% |

---

## Analytical Insights

**Revenue Analysis**
- Travel policies contribute the highest premium revenue
- Health and Auto segments show significant financial contribution

**Risk Exposure**
- Adults represent the highest claim volume
- Elders contribute moderate claim exposure
- Young Adults show comparatively lower claim amounts

**Claim Monitoring**
- Rejected claims represent a notable share of total claims
- Settled and Pending claims analyzed to evaluate operational performance

---

## Data Modeling

A **Star Schema** was implemented for optimized query performance and accurate aggregation logic.

- **Fact Table** — Centralized insurance transactions table
- **Dimension Tables** — Policy Type, Age Group, Claim Status, Policy Status
- Structured relationships established to ensure correct filter context propagation

---

## DAX Measures

```dax
Total Premium = SUM(Insurance[PremiumAmount])

Total Claim Amount = SUM(Insurance[ClaimAmount])

Active Policies =
    CALCULATE(
        COUNT(Insurance[PolicyNumber]),
        Insurance[PolicyStatus] = "Active"
    )

Loss Ratio = DIVIDE([Total Claim Amount], [Total Premium])
```

---

## Security

**Row-Level Security (RLS)** was implemented to restrict data access based on user roles, ensuring controlled visibility and governance over sensitive financial information.

---

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Power BI | Report development & visualization |
| DAX | Measure and KPI calculations |
| Power Query | Data transformation and loading |
| Star Schema | Data modeling approach |
| Excel | Source dataset |

---

## Repository Contents

```
├── Insurance_Analytics.pbix       # Power BI report file
├── dataset/                       # Sample dataset (if applicable)
├── screenshots/                   # Dashboard screenshots
└── README.md                      # Project documentation
```

---

## Getting Started

1. Clone or download this repository
2. Open `Insurance_Analytics.pbix` in Power BI Desktop
3. If using the sample dataset, connect it via **Transform Data → Data Source Settings**
4. Refresh the data model and explore the report

---

## Outcome

This solution consolidates revenue and risk KPIs into a single interactive Business Intelligence report, enabling structured financial monitoring and data-driven decision-making for insurance operations.
