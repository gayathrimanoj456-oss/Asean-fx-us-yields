# Do US Treasury yield changes predict next-day moves in ASEAN currencies?

An empirical look at how five ASEAN currencies (SGD, MYR, IDR, THB, PHP) respond to changes in the US 10-year Treasury yield, 2010–2026, using only public data.

## Summary

- **Same-day yield changes show no relationship** with ASEAN currency moves. The previous day's yield change does.
- **The next-day effect is concentrated in 2022–26.** In that period all five currencies weakened against the US dollar after a rise in the previous day's yield. The estimates range from about 0.8% (MYR) to about 2.8% (THB) per 1-percentage-point rise, which is roughly 0.08% to 0.28% per 10 basis points.
- **In 2010–15 and 2016–21 the relationship is weak, mixed or absent.** PHP in 2010–15 is significantly negative and I could not explain it (see Limitations).
- **The yield explains very little of the daily variation.** Full-sample R² is below 1% for every currency. This is a sensitivity estimate, not a forecasting tool.

All results are associations, not tests of cause and effect.

## Question

When the US 10-year yield rises, do ASEAN currencies weaken, and has that relationship changed over time?

**Hypothesis (written before running anything):** a rise in US yields weakens ASEAN currencies against the dollar, more so for currencies seen as more exposed to capital outflows. The data supported the first half in 2022–26 only, and did not clearly support the second half (THB, not IDR, had the largest estimate).

## Data

| Series | Source | Notes |
|---|---|---|
| USD/SGD, USD/MYR, USD/IDR, USD/THB, USD/PHP daily close | Yahoo Finance via `yfinance` (tickers `SGD=X`, `MYR=X`, `IDR=X`, `THB=X`, `PHP=X`) | Each is the price of 1 US dollar in local currency. **A rising number means the local currency is weaker.** |
| US 10-year Treasury yield, daily | FRED, series `DGS10` | In percent. Published to two decimals, so changes move in steps of 0.01 percentage points |

Period: 1 January 2010 to December 2026 (data downloaded in December 2026). Only public data was used.

## Method

1. Join FX and yield data on dates present in both, and drop rows with missing values.
2. Clean data errors (next section).
3. Convert levels to changes: currencies as daily percent changes, the yield as the daily change in percentage points. Regressing changes rather than levels avoids the spurious-regression problem that arises when two trending series are regressed on each other.
4. For each currency, regress the daily percent change on the yield change, using OLS with HAC (Newey-West) standard errors with 5 lags, which are robust to uneven volatility and some day-to-day correlation.
5. First run same-day, previous-day (lag) and next-day (lead) yield changes together. Then use the lag-only model, split by sub-period (2010–15, 2016–21, 2022–26).

## Data cleaning

Yahoo Finance contained clear data errors. Examples:

- **IDR on 2010-11-01:** the level was recorded at about 888 against roughly 8,900 on neighbouring days, then returned to normal. One bad level produces two fake changes (about -90% and +900%).
- **IDR in late 2013:** the same value (9,612.45) appeared repeatedly on days when neighbouring days were around 11,600–11,900, which looks like a stale or placeholder price.
- **PHP on 2016-11-17:** the level dropped to about 43.7 from about 49 and returned the next day.
- **IDR on 2013-10-21:** a one-day dip from about 11,300 to 10,758 that reversed immediately.

Before cleaning, IDR's daily standard deviation was about 19.8% and its largest moves were -90% and +903%.

**Rule:** a date is removed if any currency's level is more than 4% away from the median of the surrounding 11 trading days. Dates are removed one at a time, worst first, with the median recomputed after each removal. A one-pass version can fail when glitches come in clusters, because the median itself lands on a bad value. A whole date is dropped (not a single currency) so that every change in a row spans the same time gap.

**Why 4%:** counting flagged dates in a single pass at different thresholds gave 9 (10%), 9 (7%), 10 (5%), 12 (4%), 23 (3%) and 106 (2%). The count is almost flat down to 4–5%, then rises steeply, which suggests that below about 3% the rule starts removing ordinary volatile days. At 4%, the real stress move on 2020-03-24 is kept.

**Result:** 14 dates removed, leaving 4,212 daily observations. IDR's standard deviation fell to 0.68%, and no currency's largest daily move exceeds about 5%.

**Robustness:** every regression was also run with a 5% threshold. Results were nearly identical. The only visible difference is IDR's full-sample estimate (0.44 vs 0.48), which comes from borderline dates in 2013.

## Results

Estimated change in USD/local-currency (percent, next day) for a +1 percentage point change in the previous day's US 10-year yield. A positive value means the local currency weakened. t-statistics in brackets (HAC standard errors; the 4% cleaning version).

| Currency | 2010–15 | 2016–21 | 2022–26 | Full sample | Full-sample R² |
|---|---|---|---|---|---|
| SGD | -0.74 (-2.3) | 0.61 (2.5) | 1.71 (9.5) | 0.56 (3.4) | 0.0084 |
| MYR | 0.20 (0.5) | 0.47 (1.6) | 0.78 (3.6) | 0.49 (2.6) | 0.0026 |
| IDR | -0.12 (-0.3) | -1.02 (-1.7) | 1.78 (6.3) | 0.44 (1.8) | 0.0012 |
| THB | -0.21 (-0.4) | 0.41 (1.5) | 2.77 (9.4) | 1.14 (4.8) | 0.0097 |
| PHP | -0.94 (-4.0) | -0.53 (-1.4) | 1.69 (7.2) | 0.22 (1.3) | 0.0007 |

![Next-day FX sensitivity to the previous day's US 10Y yield change, by period](results_chart.png)

**Timing test (full sample, same-day, lag and lead together):** the same-day and lead coefficients are not significant for any currency (all |t| below 1.8). The lag coefficient is positive for all five (THB 1.14, SGD 0.56, MYR 0.49, IDR 0.43, PHP 0.22). This is consistent with Asian markets closing before US bond trading, though I did not verify Yahoo's timestamp convention.

**How to read the numbers:** the largest daily yield move in the sample is 0.30 percentage points, so the "per 1pp" figures are extrapolations. Per 10 basis points, the 2022–26 estimates are roughly 0.08% (MYR) to 0.28% (THB).

## Interpretation

- Only the 2022–26 results are strong. All five currencies have t-statistics between 3.6 and 9.5, which stays significant even after allowing for the many tests I ran (about 20 per cleaning version).
- In the earlier periods, most estimates are not distinguishable from zero. The 2016–21 estimates for IDR and PHP are negative but statistically weak, so I do not read anything into them.
- THB has the largest 2022–26 estimate, and MYR the smallest. I did not test whether the differences between currencies are statistically meaningful, so I make no claim about which currency is "more sensitive".
- The estimates describe the average response after a yield rise. With R² below 1%, most day-to-day variation in these currencies is driven by other factors.

## Limitations

- **Association only.** Yields and currencies can both respond to the same events (inflation surprises, risk-off episodes, dollar strength). I did not control for any of them.
- **PHP in 2010–15 is significantly negative (t = -4.0) and I could not explain it.** Possible explanations include risk-on periods in which US yields and capital flows into Asia rose together, or the Philippines' external position at the time. These are hypotheses and I did not test them.
- **2022–26 is a calendar window**, not a test of a rising-rate regime. The 2017–18 Fed hiking cycle falls inside 2016–21, where the effect was weak.
- **Timestamp conventions on Yahoo Finance were not verified**, so the timing explanation is an interpretation.
- **Removed dates change the calendar.** After removing dates, "yesterday" is occasionally more than one trading day back.
- **Cleaning may remove a few genuine stress days** (for example 2013-07-22 was flagged at 4% and I did not confirm whether it was a data error) and may miss small glitches. MYR and THB show large same-day moves on 2010-05-19 that I could not classify and kept.
- **Multiple testing.** I ran about 20 regressions per cleaning version. I set the follow-up tests in advance and report all of them, but individual borderline results (|t| between 2 and 3) should not be over-interpreted.
- **This project cannot test structural explanations** such as FDI inflows or trade surpluses. Those variables are published monthly or quarterly, and five currencies are too few for a cross-country comparison.

## Next steps

1. Split 2022–26 into halves to check the result is not driven by one year.
2. Compare large and small yield-move days, and rising and falling yield days.
3. Add controls: a broad US dollar index and a global risk measure such as the VIX. Check whether the PHP 2010–15 sign survives.
4. Test whether differences between currencies are statistically significant.
5. Extend to a panel of more countries to examine structural explanations.

## How to reproduce

1. Open `asean_fx_us_yields.ipynb` in Google Colab (the first cell installs `yfinance`).
2. Run all cells in order (Runtime → Run all). Data is downloaded fresh, so results may shift slightly as the data updates.
3. Libraries: `pandas`, `yfinance`, `statsmodels`, `matplotlib`.

## Author

Gayathri M Mohan · MSc Economics (International Business Economics and Finance), GIPE · linkedin.com/in/gayathri-m-mohan

*Built only from public data. This is an exploratory analysis, not investment advice.*
