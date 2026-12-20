# Forecast Fragility Analysis

**Skills:** Google Sheets · guidance vs. actuals analysis · variance bridges · scoring frameworks · FP&A forecasting

**Keywords:** Forecasting · Guidance analysis · Variance analysis · Risk assessment · Earnings analysis

Companies usually miss guidance because of assumptions that were shaky well before the miss. I wanted a way to score that ahead of time, so I built a 1–5 fragility score (higher = more fragile) and applied it to FedEx and Starbucks after their FY2025 results.

**Model (Google Sheets, view only):** [open the model](https://docs.google.com/spreadsheets/d/1sB2QI01yXh4OXWMgRuGweWf8i5V5frPYRd5M93UYoek/edit?usp=sharing)

![Forecast fragility scores](assets/fragility_scores.svg)

**What I found**
- **FedEx scores 3.8 of 5, the more fragile of the two.** Its guidance leans on one-time savings from the DRIVE restructuring program and a cost base that doesn't flex much
- **Starbucks scores 2.4.** Demand is harder to call, but its costs move more with sales and management's story has stayed consistent
- **FedEx's revenue vs. its own guidance:** on a quarterly basis (full-year guidance ÷ 4), FedEx ran 2–4% below pace in FY2024. FY2025 opened 5% below, then ran 1–2% above once guidance was cut

**How the score works:** each company gets 1–5 on demand predictability, cost flexibility, reliance on one-time items, management control and how consistent the guidance story has been. The score is the average. A next-miss simulation then shows which assumption would cause the next miss if it slipped.

**Notes:** the executive summary is in `memo/` and the full framework is in [METHODOLOGY.md](METHODOLOGY.md).

## Pipeline

```mermaid
flowchart LR
    S0["Guidance history<br/>initial and revised"]
    S1["Guidance-to-actual<br/>bridge by driver"]
    S2["Fragility score<br/>5 factors, 1–5"]
    S3["Next-miss<br/>simulation"]
    S0 --> S1 --> S2 --> S3
```
