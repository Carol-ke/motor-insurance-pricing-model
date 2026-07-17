# Private Motor Insurance Pricing Model
### A Statistical Ratemaking Case Study — Kenyan Comprehensive Private Motor

A synthetic 1,000-life motor insurance portfolio, priced end-to-end using the same
techniques a real ratemaking team would use: a Poisson GLM for claim frequency, a
Gamma GLM for claim severity, limited fluctuation credibility weighting to handle a
modestly-sized book honestly, rate-level balancing, and a full chain ladder reserving
exercise alongside the pricing.

**[View the live interactive dashboard →](https://YOURUSERNAME.github.io/motor-insurance-pricing-model/Motor_Portfolio_Dashboard.html)**
*(replace YOURUSERNAME once GitHub Pages is enabled — see repo settings)*

> All data in this project is synthetically generated. No real policyholder, client,
> or claims data is used anywhere.

## What's in this repo

| File | What it is |
|---|---|
| `Motor_Insurance_Pricing_Model.ipynb` | The full GLM fitting pipeline — data generation, frequency/severity models, credibility weighting, rate balancing. Renders directly on GitHub with all outputs and charts. |
| `Motor_Insurance_Pricing_Model.xlsx` | A live pricing engine — every premium is a formula referencing a rating factor table, not a pasted number. Includes an interactive dashboard tab with a working location filter. |
| `Motor_Insurance_Pricing_Report.docx` | Full written analysis: methodology, rating factor results, portfolio performance, loss reserving, sensitivity analysis, and recommendations. |
| `Motor_Portfolio_Dashboard.html` | Standalone interactive dashboard (Chart.js) — filter by location, risk band, or underwriting decision and watch every KPI and chart update live. |

## Method, in brief

1. **Frequency & severity GLMs** fitted on one year of simulated claims experience across seven rating factors (age, driving experience, gender, location, vehicle value, mileage, prior claims).
2. **Credibility weighting** (Mahler / Longley-Cook, full credibility = 1,082 claims) blends indicated relativities toward the base rate wherever claims volume is too thin to trust at face value.
3. **Rate-level balancing** reconciles the priced base rate to actual portfolio experience, rather than relying on a GLM intercept fitted at one thinly-populated reference cell.
4. **Risk banding** by data-driven tercile of pure premium, feeding underwriting decision rules (Accept / Accept with Loading / Refer / Decline).
5. **Chain ladder reserving** on a separately-simulated five-year paid-claims triangle, illustrating the reserving half of the actuarial control cycle.

## A finding worth mentioning

Actual-vs-expected monitoring on the simulated experience year flagged that the **High risk
band ran a 79.5% actual loss ratio against a 55% priced expectation** — the kind of signal
that should feed into the next rating review rather than being dismissed as noise. See
Section 8 of the report for the full discussion.

## Tools

Python (pandas, numpy, statsmodels), openpyxl, Chart.js.
