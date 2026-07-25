# NBE Policy Rate Transmission Decoder

Part of the **Applied Finance Suite** — Tool 4 of 4. An interactive dashboard visualizing how National Bank of Ethiopia (NBE) policy rate changes pass through to commercial lending rates.

**Live demo:** `https://fitsum-asegahegn.github.io/policy-rate-decoder/` *(update this line once actually deployed — not yet confirmed live)*

---

## What's real vs. illustrative

This dashboard deliberately mixes two kinds of data, and every panel is labeled which is which — nothing here pretends to be more rigorous than it is.

### Real, cited data
- **Policy rate (NBR):** actual National Bank Rate history — 15.00% at launch (9 Jul 2024), held through confirmed MPC decisions (Sep 2025, Dec 2025), raised to **16.00% on 13 Jul 2026**.
- **Average lending rate:** the only three officially published figures found (NBE Quarterly Bulletin, Table 4.4) — 14.8% (23/24 Q1), 14.8% (23/24 Q4), 15.0% (24/25 Q1). The line on the chart **stops there** — no newer official figure was found, and nothing past that point is interpolated or guessed.

### Illustrative, synthetic data
- Bank-by-bank pass-through speed, loan-type breakdown, regional lending rates. No public data source exists at this granularity for Ethiopia — these are plausible numbers, not real ones, and are marked "ILLUSTRATIVE" on every panel that uses them.

## Methodology: the impulse-response fan chart

NBR only launched in July 2024, so there is exactly **one** real rate-change event (the July 2026 hike) in the dataset — nowhere near enough to fit a VAR or a local-projections regression. So the fan chart doesn't pretend to be estimated:

- **Median path** — an assumed exponential decay curve:
  `pass-through(h) = 0.65 × (1 − e^(−h / 2.5))`
  where `h` is in **quarters** and `2.5` is the speed parameter (τ, also in quarters). The 65% eventual pass-through is calibrated to sub-Saharan Africa estimates (Kovanen, 2011; Saborowski & Weber, 2013). This implies a half-life of ≈1.7 quarters (~5.2 months) — computed directly in code, not hand-typed.
- **Uncertainty bands** — 800 bootstrap resamples (block length 1) drawn from the only three real lending-rate observations available, expressed as deviations from their own mean. That pool is genuinely tiny (n=3) — which is the point: small samples should produce bands that honestly reflect what little data exists, not an assumption dressed up as precision.

## Tech stack

Pure HTML/CSS/JS, [Chart.js](https://www.chartjs.org/) for all visualizations. No backend, no build step, no dependencies beyond CDN font/script includes. Single static file, deployable as-is on GitHub Pages.

## Limitations

- Bank, loan-type, and regional breakdowns are illustrative — no public data source exists for them in Ethiopia at this granularity.
- The lending-rate line has a real, visible gap: no officially published figure was found after Q1 2024/25.
- The decay curve assumes a linear, symmetric response; real pass-through may be asymmetric (faster for hikes than cuts) and state-dependent on the business cycle.
- Does not model exchange-rate channels or forward-looking expectations.
- Not for financial decision-making — this is an educational/portfolio piece.

## Data & sources

Click **"Download data + sources (JSON)"** on the live page for the full dataset, decay parameters, and citation list — or see below:

- NBE Quarterly Bulletin, First Quarter 2024/25, Table 4.4 (avg. lending rate) — nbe.gov.et
- NBE monetary policy framework launch, NBR set to 15.00%, 9 Jul 2024 — nbe.gov.et/nbe_news
- NBE MPC press releases holding NBR at 15.00%, Sep 2025 and Dec 2025 — nbe.gov.et/nbe_news
- NBE policy rate raised 15.00% → 16.00%, 13 Jul 2026 — capitalmarketethiopia.com
- Kovanen, A. (2011). *Monetary Policy Transmission in Sub-Saharan Africa.* IMF Working Paper.
- Saborowski, C., & Weber, S. (2013). *Assessing the Determinants of Interest Rate Transmission Through Conditional Impulse Response Functions.* IMF Working Paper.

## Part of the Applied Finance Suite

- [Markowitz Calculator](https://fitsum-asegahegn.github.io/markowitz-calculator/)
- [Bootstrap Forecaster](https://fitsum-asegahegn.github.io/bootstrap-forecaster/)
- [Forex Divergence Simulator](https://fitsum-asegahegn.github.io/forex-divergence-simulator/)

## License

MIT

---

**Author:** Fitsum Asegahegn, B.Sc. Statistics, Addis Ababa University
