# NASDAQ Stock Data Quality Assessment
### Data Card – META · TSLA · NFLX · INTC · AMD

> **Course:** Management & AI · Kozminski University  
> **Author:** Olaf Reiski  
> **Date:** April 2026

---

## 1. Source of Data

| Field | Details |
|-------|---------|
| **Provider** | [Yahoo Finance](https://finance.yahoo.com/) |
| **Access method** | Python library `yfinance` (open-source wrapper around the Yahoo Finance unofficial API) |
| **Data type** | Daily OHLCV – Open, High, Low, Close prices (USD) + Volume (shares) |
| **Frequency** | Business days only (weekends and US market holidays excluded automatically) |
| **Granularity** | 1 trading day per row |
| **Exchange** | NASDAQ Global Select Market |
| **Adjustments** | Prices are adjusted for splits and dividends by default in `yfinance` |
| **License** | Yahoo Finance data is free for personal/educational use; commercial redistribution is restricted |

### Selected Companies and Observation Periods

Each ticker covers a **different observation window** (ranging from 6 to 12 months) to demonstrate varied data collection scenarios.

| Ticker | Company | Sector | Period | Trading Days |
|--------|---------|--------|--------|:------------:|
| **META** | Meta Platforms Inc. | Communication Services | 2023-03-01 → 2024-03-01 | 252 |
| **TSLA** | Tesla Inc. | Consumer Discretionary | 2023-07-01 → 2024-01-01 | 126 |
| **NFLX** | Netflix Inc. | Communication Services | 2024-02-01 → 2024-10-01 | 167 |
| **INTC** | Intel Corporation | Information Technology | 2023-10-01 → 2024-06-01 | 168 |
| **AMD** | Advanced Micro Devices Inc. | Information Technology | 2024-04-01 → 2025-01-01 | 191 |

### OHLCV Column Definitions

| Column | Description |
|--------|-------------|
| `Open` | First traded price of the session (USD) |
| `High` | Highest traded price of the session (USD) |
| `Low` | Lowest traded price of the session (USD) |
| `Close` | Last traded price of the session, split/dividend-adjusted (USD) |
| `Volume` | Total shares exchanged during the session |

---

## 2. KPI Assessment

Four data quality dimensions were evaluated. Each KPI was measured programmatically in the accompanying Jupyter notebook (`kpi_notebook.ipynb`).

---

### KPI 1 – Completeness

**Definition:** Percentage of non-null values across all OHLCV columns for each ticker.

**Formula:**
$$\text{Completeness} = \frac{\text{Non-null values}}{\text{Total expected values}} \times 100\%$$

| Ticker | Open | High | Low | Close | Volume | **Avg Completeness** |
|--------|:----:|:----:|:---:|:-----:|:------:|:-------------------:|
| META | 100% | 100% | 100% | 100% | 100% | **100.00%** |
| TSLA | 100% | 100% | 100% | 100% | 100% | **100.00%** |
| NFLX | 100% | 100% | 100% | 100% | 100% | **100.00%** |
| INTC | 100% | 100% | 100% | 100% | 100% | **100.00%** |
| AMD  | 100% | 100% | 100% | 100% | 100% | **100.00%** |

**Result:** All five datasets achieved **100% completeness** – no missing values detected in any OHLCV field.

![Completeness Heatmap](kpi_completeness.png)

---

### KPI 2 – Latency

**Definition:** Two sub-metrics are measured:
1. **API Fetch Latency** – wall-clock time (ms) from request to receiving data
2. **Business Day Gap** – number of business days between the last available record and the requested end date

| Ticker | Last Available Date | Expected End | Business Day Gap | Fetch Latency | Status |
|--------|--------------------|--------------|-----------------:|:-------------:|:------:|
| META | 2024-02-29 | 2024-03-01 | 0 | ~504 ms | ✅ PASS |
| TSLA | 2023-12-29 | 2024-01-01 | 0 | ~146 ms | ✅ PASS |
| NFLX | 2024-09-30 | 2024-10-01 | 0 | ~74 ms | ✅ PASS |
| INTC | 2024-05-31 | 2024-06-01 | 0 | ~131 ms | ✅ PASS |
| AMD  | 2024-12-31 | 2025-01-01 | 0 | ~80 ms | ✅ PASS |

**Threshold:** Business Day Gap ≤ 3 → PASS. Fetch latency < 1000 ms → acceptable for batch workflows.

**Result:** All requests completed with **0-day data lag** and sub-second fetch times. NFLX and AMD were the fastest (< 100 ms).

![Latency Chart](kpi_latency.png)

---

### KPI 3 – Accuracy

**Definition:** Percentage of rows passing each internal price-logic validation rule.

**Rules applied:**
| Rule | Description |
|------|-------------|
| R1: High ≥ Low | Intraday high must not be lower than intraday low |
| R2: Close in [Low, High] | Closing price must fall within the day's range |
| R3: Open in [Low, High] | Opening price must fall within the day's range |
| R4: Volume > 0 | At least one share must have been traded |
| R5: All prices > 0 | No negative or zero price values |

| Ticker | R1: High≥Low | R2: Close in Range | R3: Open in Range | R4: Volume>0 | R5: Prices>0 | **Overall Accuracy** |
|--------|:------------:|:------------------:|:-----------------:|:------------:|:------------:|:-------------------:|
| META | 100% | 100% | 100% | 100% | 100% | **100.00%** |
| TSLA | 100% | 100% | 100% | 100% | 100% | **100.00%** |
| NFLX | 100% | 100% | 100% | 100% | 100% | **100.00%** |
| INTC | 100% | 100% | 100% | 100% | 100% | **100.00%** |
| AMD  | 100% | 100% | 100% | 100% | 100% | **100.00%** |

**Result:** All five datasets passed every accuracy rule with **100% accuracy** – zero internally inconsistent price records detected.

![Accuracy Chart](kpi_accuracy.png)

---

### KPI 4 – Consistency

**Definition:** Structural and statistical regularity of the time series. Three checks are performed:

1. **Duplicate dates** – each trading day must appear exactly once
2. **Date gaps** – no unexplained gaps longer than 5 calendar days
3. **Stationarity (ADF test)** – Augmented Dickey-Fuller test on Close prices; price series are expected to be *non-stationary* (random walk), which is the normal behavior for raw stock prices

| Ticker | ADF Statistic | ADF p-value | Stationary? | Daily Return Std | Duplicate Dates | Date Gaps >5d | **Score** |
|--------|:-------------:|:-----------:|:-----------:|:----------------:|:---------------:|:-------------:|:--------:|
| META | -0.83 | 0.9927 | No (expected) | 2.35% | 0 | 0 | ✅ PASS |
| TSLA | -2.46 | 0.1494 | No (expected) | 2.96% | 0 | 0 | ✅ PASS |
| NFLX | -1.55 | 0.5529 | No (expected) | 1.67% | 0 | 0 | ✅ PASS |
| INTC | -1.17 | 0.8202 | No (expected) | 2.52% | 0 | 0 | ✅ PASS |
| AMD  | -2.22 | 0.2067 | No (expected) | 2.89% | 0 | 0 | ✅ PASS |

> **Note on stationarity:** A high ADF p-value (> 0.05) means we *cannot reject* the null hypothesis of a unit root – confirming that raw price series follow a random walk, which is the standard and expected behavior for stock price data. This is consistent and not a data quality issue.

**Result:** No duplicate dates, no unexplained date gaps. Volatility (daily return std) ranges from **1.67% (NFLX)** to **2.96% (TSLA)**, in line with historical norms for these stocks.

![Consistency Chart](kpi_consistency.png)

---

### KPI Composite Dashboard

| Ticker | Completeness | Latency Score | Accuracy | Consistency | **Composite Score** |
|--------|:-----------:|:-------------:|:--------:|:-----------:|:------------------:|
| META | 100.00 | 100 | 100.00 | 100 | **100.00 / 100** |
| TSLA | 100.00 | 100 | 100.00 | 100 | **100.00 / 100** |
| NFLX | 100.00 | 100 | 100.00 | 100 | **100.00 / 100** |
| INTC | 100.00 | 100 | 100.00 | 100 | **100.00 / 100** |
| AMD  | 100.00 | 100 | 100.00 | 100 | **100.00 / 100** |
| **Average** | | | | | **100.00 / 100** |

![KPI Dashboard](kpi_dashboard.png)

---

## 3. Visualizations

| Chart | File |
|-------|------|
| Close price time series | `close_price_series.png` |
| Daily trading volume | `volume_charts.png` |
| Close price distributions | `price_distributions.png` |
| KPI – Completeness heatmap | `kpi_completeness.png` |
| KPI – Latency bar chart | `kpi_latency.png` |
| KPI – Accuracy grouped bars | `kpi_accuracy.png` |
| KPI – Consistency volatility | `kpi_consistency.png` |
| KPI – Composite dashboard | `kpi_dashboard.png` |

---

## 4. Conclusion

This assessment evaluated **five NASDAQ-listed companies** (META, TSLA, NFLX, INTC, AMD) across **four data quality dimensions** using historical daily OHLCV data retrieved from Yahoo Finance via `yfinance`.

### Key Findings

| Dimension | Finding |
|-----------|---------|
| **Completeness** | All datasets are 100% complete – Yahoo Finance delivers fully populated OHLCV fields with no missing records for these major-cap tickers |
| **Latency** | Data retrieval is fast (74–504 ms per ticker) and the last available record aligns with the requested end date – the feed has zero observable lag for historical queries |
| **Accuracy** | All five price-logic validation rules pass at 100% – the data is internally self-consistent, with no erroneous records (e.g., Close > High or negative prices) |
| **Consistency** | No duplicate dates or unexplained gaps; ADF tests confirm that raw price series behave as expected random walks, and daily return volatility is within historically normal ranges |

### Limitations

1. **Survivorship bias** – all selected companies are currently trading; delisted stocks are excluded from this source.
2. **Unofficial API** – `yfinance` reverse-engineers Yahoo Finance endpoints; data definitions or availability may change without notice.
3. **Historical data only** – latency was measured for historical batch requests; real-time streaming data would exhibit higher and more variable latency.
4. **Rate limiting** – bulk concurrent downloads may trigger throttling; production pipelines should implement request delays.
5. **Currency** – all prices are in USD; no multi-currency normalization was performed.

### Overall Assessment

> **The dataset demonstrates excellent quality for educational analysis, exploratory data analysis (EDA), and AI/ML model development.** All four KPIs achieved maximum scores (100/100 composite), confirming that Yahoo Finance via `yfinance` is a reliable, low-latency source for well-established NASDAQ equities over historical windows of 6–12 months.

---

## Repository Structure

```
nasdaq-stock-kpi/
├── kpi_notebook.ipynb        # Full analysis notebook (executable)
├── README.md                 # This data card
├── close_price_series.png    # Time series visualizations
├── volume_charts.png
├── price_distributions.png
├── kpi_completeness.png
├── kpi_latency.png
├── kpi_accuracy.png
├── kpi_consistency.png
└── kpi_dashboard.png
```

## How to Reproduce

```bash
pip install yfinance pandas numpy matplotlib seaborn statsmodels jupyter
jupyter notebook kpi_notebook.ipynb
```
