# Demand Forecasting and Inventory Policy Simulation

**Can a weather-aware demand forecast reduce waste and stockouts compared with a simple "days of cover" rule?**

This project forecasts daily demand, converts forecast error into safety stock and order-up-to levels, and simulates ordering day by day (lead time, shelf life, lost sales) to compare two inventory policies on cost and service level.

It is an independent, public-data rebuild of a technique I used in a previous retail operations role. It does not use or reproduce any employer data.

> **Data note:** The included sample dataset is **synthetic**. Its weather effects are built in by design, so savings shown on it demonstrate the method, not real-world results. Quote numbers only from runs on real data, and state the source.

> **AI disclosure:** Built with AI assistance (Claude). I framed the problem, ran and validated the experiments across several items, and wrote up the findings.

---

## Question and approach

| Step | What it does |
|---|---|
| 1. Data | Daily sales for one item at one store, plus daily temperature and precipitation |
| 2. Forecast | Gradient boosting with calendar, weather and lagged-demand features, compared with simple baselines |
| 3. Policy | **A:** rule of thumb (trailing 28-day average × days of cover). **B:** forecast-driven order-up-to level with safety stock from measured forecast error |
| 4. Simulation | Daily review, lead time, shelf life (FIFO, expiry), lost sales, and costs for holding, waste and lost margin |
| 5. Evaluation | Each policy's one parameter is tuned on a calibration period, then scored once on an untouched test period |

### Design choices that matter
- **Chronological splits** (train, calibration, test), with no random shuffling.
- **No leakage:** every lag feature is at least 7 days old, so a forecast for day *t + j* (j ≤ 7) uses only information available at the end of day *t*.
- **Weather treated as a forecast:** the model trains on actual weather; calibration and test use actual weather plus noise.
- **Fair comparison:** both policies have one tuning parameter, tuned on the same data, with cost-versus-service frontier charts.

---

## Repository structure

```
.
├── inventory_demand_forecasting.ipynb   # the full analysis
├── data/
│   └── sample_retail_sales_SYNTHETIC.csv
├── outputs/                             # created when you run the notebook
│   ├── summary.md
│   ├── sensitivity_results.csv
│   └── policy_comparison_test.csv
└── README.md
```

---

## Quick start

### Option 1: Google Colab
1. Open [colab.research.google.com](https://colab.research.google.com), then **File → Upload notebook**, and choose `inventory_demand_forecasting.ipynb`.
2. Upload `sample_retail_sales_SYNTHETIC.csv` in the Files pane (folder icon).
3. In the configuration cell, set:
   ```python
   DATA_PATH = "sample_retail_sales_SYNTHETIC.csv"
   DATE_COL, UNITS_COL = "date", "units"
   FILTERS = {"store": "S1", "item": "cold_drinks"}
   ```
4. **Runtime → Run all**, then read the outputs under each section.

### Option 2: Run locally
```bash
pip install numpy pandas matplotlib scikit-learn requests jupyter
jupyter notebook inventory_demand_forecasting.ipynb
```
Set `DATA_PATH = "data/sample_retail_sales_SYNTHETIC.csv"` and run all cells.

---

## Using your own data

Any CSV with a date column and a daily units column works.

| Setting | Meaning |
|---|---|
| `DATA_PATH` | Path to your CSV |
| `DATE_COL`, `UNITS_COL` | Your column names for date and units sold |
| `FILTERS` | Pick one item at one store, e.g. `{"store": 1, "item": 5}` |
| `LAT`, `LON` | Location for weather, if your CSV has no weather columns |

- If the CSV contains `temp_c` and `precip_mm` columns, they are used directly.
- Otherwise weather is downloaded from the [Open-Meteo](https://open-meteo.com/) historical archive (free, no key). If that fails, the notebook says so and falls back to synthetic weather.
- Set `LEAD_TIME_DAYS` (7 or less), `SHELF_LIFE_DAYS`, `UNIT_COST`, `UNIT_PRICE` and `HOLDING_COST_PER_UNIT_DAY` to match your product. These are assumptions; state them when you report results.

Do not publish confidential or employer-owned sales data. Use public datasets whose licences allow derived work.

---

## Sample dataset (synthetic)

`sample_retail_sales_SYNTHETIC.csv` has 13,140 rows: 3 stores × 4 items × 3 years (2021-2023).

| Column | Meaning |
|---|---|
| `date` | Day |
| `store` | S1, S2, S3 |
| `item` | `cold_drinks`, `hot_coffee`, `fresh_sandwiches`, `bread` |
| `units` | Daily units sold |
| `temp_c`, `precip_mm` | Daily weather (one shared synthetic series) |

The items differ on purpose: cold drinks rise with temperature, hot coffee falls with it, sandwiches have a mild effect, and bread has none.

---

## Results

> **These results come from the synthetic sample dataset**, where the weather effect is built in by design. They show the method working as intended; they are not evidence about real stores. Replace or extend this section with real-data runs before drawing conclusions.

**Run:** `cold_drinks` at store `S1` | 1,095 days (2021-01-01 to 2023-12-31) | chronological split: 70% train, 15% calibration, 15% test (test = last 15% of days, 2023-07-20 to 2023-12-31)

**Setup:** daily review, lead time 2 days, shelf life 3 days, lost sales (no backorders), target fill rate 97%, unit cost 1.20, price 3.00, holding cost 0.02 per unit per day.

### Forecast accuracy (test period, WAPE, lower is better)

| Model | WAPE |
|---|---|
| 4-week weekday average (baseline) | 21.4% |
| Gradient boosting, no weather | 20.0% |
| Gradient boosting, with weather | **19.7%** |

### Policy comparison (test period, parameters tuned on the calibration period)

| Metric | A: rule of thumb | B: forecast-driven | Change |
|---|---|---|---|
| Fill rate | 100.0% | 99.7% | -0.3 pts |
| Average stock on hand (units) | 136 | 93 | -32% |
| Waste (units) | 429 | 173 | -60% |
| Total cost | 945 | 592 | **-37.4%** |

### What this shows

- **Most of the gain comes from safety stock, not from weather.** Adding weather improved forecast error only slightly (20.0% to 19.7%). Setting safety stock from measured forecast error is what cut stock held and waste.
- **Service level is not exactly equal.** The forecast-driven policy's fill rate is slightly lower (99.7% vs 100.0%). Check the cost-versus-service frontier chart in the notebook for a comparison across operating points.
- **Waste is a large cost here** because of the short 3-day shelf life. With long shelf life, the gap would be smaller.

### Still to add

Run the other items and report every one, including those where the method does not help.

| Item | WAPE (weekday avg / GBM no weather / GBM weather) | Total cost A / B | Change |
|---|---|---|---|
| `cold_drinks` (store S1) | 21.4% / 20.0% / 19.7% | 945 / 592 | -37.4% |
| `hot_coffee` | `[ ]` | `[ ]` | `[ ]` |
| `fresh_sandwiches` | `[ ]` | `[ ]` | `[ ]` |
| `bread` (no weather effect) | `[ ]` | `[ ]` | `[ ]` |

Also add the sensitivity table (`sensitivity_results.csv`) across lead times and shelf lives, and one run on a **real public dataset** with its source and licence.

> Expected pattern by construction: the weather-sensitive item benefits most, while the weather-insensitive item (`bread`) may do worse under the forecast-driven policy, because a simple trailing average is already close to optimal when demand is stable.

---

## Limitations

- One item at one store per run; real operations have many items with shared trucks, case packs and shelf space.
- No order costs or minimum order quantities.
- Lost sales are not backordered; no substitution is modelled.
- Forecast-error σ is estimated once on the calibration period rather than on a rolling basis.
- Weather forecast error is simulated (actual plus noise), not taken from archived forecasts.
- On synthetic data the tested effect is built in.

## Possible extensions

1. Add promotions and holidays as features.
2. Use quantile models or prediction intervals for safety stock.
3. Add order costs, case packs and (s, S) policies.
4. Run across many items and rank where forecasting adds the most value.
5. Re-estimate forecast error on a rolling basis.

---

## Method notes (short)

- **WAPE** = total absolute error ÷ total actual demand.
- **Order-up-to level (Policy B)** = forecast demand over the lead time + *z* × σ<sub>L</sub>, where σ<sub>L</sub> is the standard deviation of lead-time forecast error on the calibration period.
- **Policy A** = trailing 28-day mean demand × (lead time + *k* days of cover).
- The notebook's final section contains questions and answers explaining and defending each design choice.

## Licence

`[Choose a licence, e.g. MIT, and add a LICENSE file.]` The sample dataset is synthetic and free to use.

## Author

Deep Singh Bharaj | [LinkedIn](https://linkedin.com/in/dsbharaj) | [GitHub](https://github.com/dsbharaj-blip)
