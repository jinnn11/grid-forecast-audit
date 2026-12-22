# Are US electricity demand forecasts getting worse?

Every day, US grid operators forecast the next day's electricity demand, hour by hour, and
EIA-930, the standard public source of hourly US grid data, publishes those forecasts next to
actual demand. I audited ten years of it, 2016 to 2025, to see whether the forecasts are getting
worse. As published, error rises slightly, but most of that rise comes from three errors in the
data, which I confirmed against the operators' own records; corrected, the trend is flat. Anyone
training or judging forecasting models on this dataset inherits these errors.

[Detailed results](RESULTS.md) · [Audit report](results/audit.md) ·
[Checks against operator data](results/operator_check.md) ·
[The analysis plan, written before any forecast was scored](docs/step3_audit_plan.md)

![Nationwide day-ahead forecast error by year, 2016–2025, as published and with the three data errors corrected](results/figures/national_by_year.png)

*Nationwide forecast error by year, over the 50 grid regions with enough data in every year: as
published (blue) and with the three errors corrected (orange). The 2025 jump disappears once they
are corrected.*

## What I found

- **The California ISO's demand runs an hour late in EIA-930** for about four of the ten years:
  January to September 2016, and June 2022 to December 2025. Its forecast is on time, so each
  hour's forecast was scored against the previous hour's demand.
- **Its demand also counts the power used to charge its grid batteries.** Its forecast leaves
  that out, as EIA's own rules say demand should, so the gap grows as California adds batteries.
  Fixing both errors cuts the California ISO's 2025 forecast error from about 8% of demand to
  about 2%.
- **From 7 May 2025, the Southwest Power Pool forecast in EIA-930 stops matching the operator's
  own.** It runs 11 to 14% higher, and nothing in the files says why.
- **With the three errors corrected, the nationwide trend is flat.** As published, 2025 is the
  worst of the ten years; corrected, it is the eighth-worst.

One caveat: I checked operator data only for the largest regions whose forecasts looked bad, after
the planned analysis was done, so an error that made a forecast look better than it is would not
have been found.

## How it works

1. **Data.** All 22 six-month EIA-930 files, July 2015 to June 2026: 6.1 million hourly records
   from 72 balancing authorities (BAs), the operators that each balance supply and demand in one
   area of the grid. EIA revises these files in place, so each file's SHA-256 hash is recorded.
2. **Cleaning that can't flatter the forecasts.** Six rules drop zero or negative values, demand
   stuck at one value for six hours or more, the week around a BA starting, stopping or changing
   its boundaries, hours where EIA replaced the reported demand with its own estimate, hours where
   demand doesn't add up with generation and flows to and from neighbours, and BAs left with less
   than a year of data. No rule looks at forecast error, so the cleaning can't hide real forecast
   misses. 98% of the hours with both demand and a forecast are kept.
3. **The plan first.** The metrics, questions and robustness checks were committed to git before
   any forecast error was computed.
4. **Scoring.** Each BA's day-ahead forecast is scored by mean absolute percentage error (MAPE),
   the average hourly miss as a share of demand, and against a naive forecast that repeats demand
   from 24 hours earlier. Trends use a Theil–Sen slope and a Mann–Kendall test, and the whole
   audit is re-run under five planned variations.
5. **Checking the data against the operators.** For the largest BAs that lose to the naive
   forecast, EIA-930 is lined up hour by hour with the operators' own published data from the
   California ISO and the Southwest Power Pool. That is where the three errors turned up. Each
   correction runs as an extra variation; the planned results stay as published.

![Overview: (a) the planned audit of EIA-930 as published, from data-quality rules to forecast error, five questions and robustness variants; (b) EIA-930 lined up with California ISO and Southwest Power Pool data, the three errors found, their corrections and the variants that use them](results/figures/overview.png)

*(a) The planned analysis, on EIA-930 as published. (b) The check against operator data, the
three errors it found, and their corrections.*

Tools: Python, pandas, pyarrow, matplotlib, and pytest (138 tests).

## Run it

Python 3.11 and [uv](https://docs.astral.sh/uv/). Run the commands in this order. Downloads go
one at a time into `data/raw/` and skip files already there; the tests never touch the network.

```sh
uv sync
uv run python -m grid_audit.download_history    # the 22 EIA-930 BALANCE files
uv run python -m grid_audit.data_check          # results/data_check.md (go/no-go, Jan–Jun 2026)
uv run python -m grid_audit.build_history       # data/processed/balance.parquet, results/schema_check.md
uv run python -m grid_audit.quality_rules       # results/quality_rules_proposal.md
uv run python -m grid_audit.truth_check         # results/demand_truth.md
uv run python -m grid_audit.data_quality        # results/data_quality.md, data/balance_exemptions.csv
uv run python -m grid_audit.download_operators  # CAISO and SPP files, into data/raw/operators/
uv run python -m grid_audit.audit               # results/audit.md, results/figures/
uv run python -m grid_audit.operator_check      # results/operator_check.md, results/operator_files.csv
uv run python -m grid_audit.ciso_check          # results/ciso_check.md
uv run python -m grid_audit.battery_check       # results/battery_check.md (exploratory)
uv run pytest -q
```

The audit reads the cached SPP files for its corrections, so `download_operators` comes before
it. Code layout and data rules: [CONTRIBUTING.md](CONTRIBUTING.md).

## Results in more detail

- **Accuracy in 2025.** The typical BA's forecast misses by 4.16% of demand (median MAPE across
  the 53 BAs with enough data). 19 of the 53 do worse than the naive forecast, 17 once the errors
  are corrected, and none of those 17 is among the 10 largest BAs.
- **The rise as published is fragile.** National error rises 0.061 percentage points a year
  (Mann–Kendall p = 0.049), but the median BA shows no clear trend, and three of the five planned
  variations turn the national verdict to no clear trend. With all three corrections the slope is
  0.009 points a year (p = 0.721).
- **Individual BAs move both ways.** Of the 52 BAs with at least eight years of data, 11 got worse
  and 10 got better as published, and 10 and 10 with the corrections.
- **When forecasts miss most:** on holidays (on Thanksgiving the typical BA's error is 1.24 times
  its error on comparable days) and on winter days of extreme peak demand (1.18 times).
- **Faster demand growth didn't bring bigger errors.** Across 49 BAs, the change in error from 2019
  to 2025 is unrelated to demand growth (Spearman ρ = −0.004).

[RESULTS.md](RESULTS.md) has the exact figures behind every claim here, the robustness table, the
data-quality rules, what was planned and what was added later, and the limitations. Every table is
in [results/audit.md](results/audit.md); the operator checks are in
[results/operator_check.md](results/operator_check.md) and
[results/ciso_check.md](results/ciso_check.md).

## Data

- [EIA-930](https://www.eia.gov/electricity/gridmonitor/sixMonthFiles/), the six-month BALANCE
  files of EIA's Hourly Electric Grid Monitor. EIA revises them in place: the results are for the
  files hashed in [results/schema_check.md](results/schema_check.md), and a fresh download may
  differ.
- Operator data, for the checks only: CAISO OASIS (load and day-ahead forecast), CAISO Today's
  Outlook (battery output) and SPP Marketplace (load forecasts). All are public and need no
  account; every file's URL and SHA-256 is in
  [results/operator_files.csv](results/operator_files.csv).
- Downloads are cached in `data/raw/`, which is not committed.

## Author

Nathan Sankaran · [Website](https://www.swaminathansankaran.com) · [GitHub](https://github.com/jinnn11)
