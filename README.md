# Reservoir Storage Forecasting & Capacity Planning

An Excel model over five years of daily telemetry from Telangana's major reservoirs. It forecasts storage one month ahead during the drawdown season and answers the operational question behind it: **given where storage is now, does the system reach the next monsoon before hitting critical?**

Built on 19,770 reservoir-days published by the Telangana Irrigation & CAD Department. Every number in the workbook is measured or derived — three assumptions in total, all labelled and confined to one sheet.

---

## Headline results

| | |
| --- | --- |
| Panel | 10 reservoirs × 1,977 days, 2021-01-01 → 2026-05-31 |
| Source files consolidated | 65 monthly CSVs, via Power Query |
| Forecast accuracy | **3.40% MAPE** on a held-out water year |
| Naive baseline | 6.95% MAPE |
| Reservoirs passing the data-integrity test | **2 of 10** — holding 69% of modelled capacity |
| Rows reporting physically impossible storage | 1,297 (6.6%), 99% from two reservoirs |

---

## The three things worth reading

### 1. The data validates against a conservation law

Storage, inflow and outflow are related by physics:

```
Δstorage (TMC) = (inflow − outflow) cusecs × 86,400 s ÷ 1e9 cft
               = net flow × 8.64e-05
```

Regressing observed daily change in storage against net flow recovers that constant from the data alone:

| Reservoir | Capacity (TMC) | Recovered slope | Error vs theory | Verdict |
| --- | --- | --- | --- | --- |
| Srisailam | 215.8 | 8.6387e-05 | **0.01%** | PASS |
| Nagarjuna Sagar | 312.0 | 8.6491e-05 | **0.11%** | PASS |
| Lower Manair Dam | 24.1 | 7.9509e-05 | 7.98% | MARGINAL |
| Sri Ram Sagar | 80.5 | 8.0240e-05 | 7.13% | FAIL |
| Sri Pada Yellampally | 20.2 | 3.3476e-05 | 61.25% | FAIL |
| Dr. KLRS Pulichintala | 45.8 | 3.2220e-05 | 62.71% | FAIL |
| Jurala | 9.7 | 1.6085e-05 | 81.38% | FAIL |
| Nizam Sagar | 17.8 | 1.3121e-05 | 84.81% | FAIL |
| Singur | 29.9 | 1.0872e-05 | 87.42% | FAIL |
| Kaddam | 4.7 | −6.8309e-03 | 8006% | FAIL |

This does two things. It confirms the units empirically rather than by assumption, and it turns the residual into a per-reservoir quality score.

**A failed balance does not always mean bad data.** Barrages and lift-scheme reservoirs have un-metered inflow and outflow, so their reported flows genuinely cannot close the balance. The test measures self-consistency, not correctness.

### 2. A chart caught what the validation table missed

The seasonal heatmap showed September 2021 at 1,758 TMC against 466–751 in every other September. The entire excess was **Kaddam**, reporting a mean of 1,044 TMC that month against a stated capacity of **4.7 TMC** — a peak of **5,422× capacity**.

It and Sri Ram Sagar were corrupting the system storage series, the seasonal index, and every forecast built on top. Excluding them:

| | Before | After |
| --- | --- | --- |
| Forecast MAPE | 6.47% | **3.40%** |
| Peak / trough ratio | 3.15× | 2.28× |
| Peak month | September | October |

Numeric checks had run clean over this data for hours. Plotting it exposed the fault in seconds.

### 3. The first forecasting model failed, and the second one needed reframing

A trend-plus-seasonal-index model forecasting 12 months ahead was built first. **It scored 31.4% MAPE against a 12.6% seasonal-naive baseline** — materially worse than assuming next year looks like last year. It is documented here rather than quietly deleted.

The problem was the question, not the technique. Reservoir operators do not need a 12-month level forecast; they need to know whether current storage survives until the monsoon. Re-scored one month ahead across the dry season of a held-out water year:

| Method | MAPE |
| --- | --- |
| **Seasonal ratio — shipped** | **3.40%** |
| 50/50 blend (seasonal ratio + 3-month trend) | 5.67% |
| Seasonal naive — baseline | 6.95% |
| 3-month linear trend (`FORECAST.LINEAR`) | 9.97% |
| Persistence | 12.35% |

The seasonal ratio ships despite the blend scoring close, because it has no tuned weight — there is no fitted parameter to justify.

`forecast(t) = actual(t−1) × index(t) ÷ index(t−1)`, with the seasonal index built from training months only. Trained on 2021-01 → 2025-05 (53 months), held out 2025-06 → 2026-05, scored on the 8 dry-season months.

---

## Days cover: correct arithmetic, wrong domain

Days cover — storage divided by release rate — is the operational metric the model exists to produce. Measured naively it reported **12 days of cover for a system that was 94.7% full.**

The arithmetic was right. October outflow is monsoon spill: water leaving a full reservoir *because* it is full, not because anyone is drawing it down.

| Release-rate definition | Days cover at 2025-10-01 (95% full) |
| --- | --- |
| Trailing 30-day outflow | 12 |
| Trailing 90 days, excluding spill days | 17 |
| **Trailing 365 days, dry-season non-spill days only** | **154** |

Excluding spill alone was insufficient, because monsoon throughput stays high well below the spill threshold. Outflow only approximates demand during drawdown, so that is where the rate is now measured.

With that fixed, the model produces a real answer: **from 1 October 2025, at the measured dry-season release rate, the system runs 105 days short of the next monsoon.**

---

## Data

**Source:** [Telangana Irrigation & CAD Department — Daily Reservoir Storage Levels](https://data.telangana.gov.in/dataset/telangana-irrigation-cad-department-daily-reservoir-storage-levels), Telangana Open Data Portal. Open Government Data licence, no login or API key.

**Reproducing it:** `PowerQuery_Script.txt` in this repo. Paste into Excel via *Data → Get Data → Blank Query → Advanced Editor*. It generates the month range, handles both URL patterns the portal has used, skips missing months, and consolidates 65 files into a typed panel. Verified to return **19,770 rows — matching the workbook exactly.**

**Why 10 reservoirs and not 82:** the source carries 82 names, but 72 report zero storage on more than 90% of days. Only 10 have continuous records.

**Known defects, all surfaced on the Validation sheet:**

- 1,297 rows (6.6%) report storage above stated capacity — Kaddam 878, Sri Ram Sagar 406, every other reservoir ≤ 4
- The value `175.46` appears in 9 rows across 8 different reservoirs — a copy artefact
- 2 rows report negative inflow

---

## Workbook

| Sheet | Contents |
| --- | --- |
| **Dashboard** | Coverage, integrity, forecast score, seasonality, capacity position |
| **Method** | Source, grain, units, exclusion criteria, assumptions, limitations |
| **Data** | 19,770 rows × 25 columns; 9 source, 16 derived. Helper columns collapsed |
| **Validation** | Per-reservoir balance regression, capacity violations, integrity checks |
| **Seasonality** | Monthly means, seasonal index, drawdown rate |
| **Forecast** | 65-month series, four methods scored side by side |
| **Capacity Model** | Days cover, depletion date, 6 × 7 sensitivity grid |
| **Power Query** | The M script and how to run it |

Live formulas throughout — no pasted values in any analytical sheet.

**Try this:** on the Capacity Model sheet, change the as-of date in `B10` to `01-Oct-2025`. The entire model replays from that date and the sensitivity grid flips from surplus to shortfall.

---

## Assumptions

Three, all shaded on the Capacity Model sheet:

1. Critical threshold at 10% of capacity
2. Release-rate multiplier, default 1.00×
3. Scenario as-of date

Monsoon onset is derived from the as-of date rather than assumed independently. Everything else is measured.

---

## Limitations

- **Five monsoons is thin** for a seasonal index. Stated rather than buried.
- **Two different exclusion tests** are used deliberately. The flow test gates days cover, which divides by outflow. The storage test gates the forecast series, which uses storage only. A reservoir can fail one and pass the other.
- **The Data sheet holds landed values.** The Power Query script is verified against the live portal but is not wired to rebuild the sheet on refresh; the sheet carries 16 derived columns the query does not produce.
- **Days cover assumes release rates resemble last dry season.** Real operations taper releases as storage falls.

---

## Verification

Every formula recalculated and checked before release: **zero `#REF!`, `#VALUE!`, `#DIV/0!` or `#NAME?` cells across all eight sheets**, confirmed against Excel's own computed values. The Power Query row count was confirmed independently against the workbook.

---

*Built in Excel with Power Query. Data © Government of Telangana, Open Government Data licence.*
