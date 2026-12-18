# Forecast Fragility Analysis

Scores how fragile company guidance is. The question is where a forecast would break first, before a miss shows up. It's applied to FedEx and Starbucks after their FY2025 results.

**Model (Google Sheets, view only):** [open the model](https://docs.google.com/spreadsheets/d/1sB2QI01yXh4OXWMgRuGweWf8i5V5frPYRd5M93UYoek/edit?usp=sharing)

![Forecast fragility scores](assets/fragility_scores.svg)

## Results

- **FedEx scores 3.8 of 5.** Its guidance leans on one-time restructuring savings (the DRIVE program) and a rigid cost base
- **Starbucks scores 2.4.** Demand is harder to call, but its costs flex more and management's story has been more consistent
- **Revenue guidance vs. actuals:** guidance is compared on a quarterly-equivalent basis (full-year guidance ÷ 4). FedEx ran 2–4% below that pace in FY2024. FY2025 opened 5% below it, then ran 1–2% above after guidance was cut

## How It Works

1. **Guidance history:** initial and revised guidance against actual revenue and margins, by quarter
2. **Guidance-to-actual bridge:** each gap is split into drivers (volume, labor, fuel, one-time items) and tagged as controllable or not
3. **Fragility score:** a 1–5 score on demand predictability, cost flexibility, reliance on one-time items, management control and narrative consistency
4. **Next-miss simulation:** shows which assumption would cause the next miss if it slipped

## Files

```
memo/      executive summary
assets/    score chart and model screenshots
```

Full framework and screenshots: [METHODOLOGY.md](METHODOLOGY.md)
