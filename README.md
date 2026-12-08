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

> Replace this section with results from your own run on **real data**. Keep weak results in.

**Dataset:** `[name, source, licence]` | **Items tested:** `[list]` | **Test period:** `[dates]`

**Forecast accuracy (test WAPE, lower is better)**

| Item | Weekday average | GBM without weather | GBM with weather |
|---|---|---|---|
| `[item 1]` | `[ ]%` | `[ ]%` | `[ ]%` |
| `[item 2]` | `[ ]%` | `[ ]%` | `[ ]%` |

**Policy comparison (test period)**

| Item | Fill rate A / B | Avg stock A / B | Waste A / B | Total cost A / B | Change |
|---|---|---|---|---|---|
| `[item 1]` | `[ ]` | `[ ]` | `[ ]` | `[ ]` | `[ ]%` |
| `[item 2]` | `[ ]` | `[ ]` | `[ ]` | `[ ]` | `[ ]%` |

**Key findings**
- `[Where forecasting helped, and by how much]`
- `[Where it did not help, and why]`
- `[Effect of lead time and shelf life from the sensitivity table]`

*On the synthetic sample, the weather-sensitive item (cold drinks) benefited from the forecast-driven policy, while the weather-insensitive item (bread) did worse. This is the expected pattern by construction, and is a check that the code behaves sensibly.*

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

`[Your name]` | [LinkedIn](https://linkedin.com/in/dsbharaj) | [GitHub](https://github.com/dsbharaj-blip)
