# ⚡ Power Outage Modelling — Indian States
## Bayesian-Markov Stochastic Framework

> **States covered:** Tamil Nadu · Karnataka · Rajasthan · Haryana · Assam · West Bengal  
> **Data sources:** NASA POWER API (weather) · GRID-INDIA/POSOCO (power demand)  
> **Novelty:** Bayesian weather integration into Markov chain transition matrices

---

## Project Structure

```
power_outage_project/
├── config.py                    ← Shared state definitions, thresholds, paths
│
├── PYTHON PIPELINE
├── step1_fetch_weather.py       ← NASA POWER API → weather_2021_2024.csv
├── step2_fetch_grid_data.py     ← POSOCO CSV → posoco_demand_filtered.csv
├── step3_classify_states.py     ← Merge + classify grid states (0/1/2)
├── step4_markov_model.py        ← Build transition matrices + steady-state
├── step5_bayesian_update.py     ← Bayesian P(Outage | Weather) time series
├── step6_prediction_engine.py   ← Full prediction for any state + date
├── step7_visualizations.py      ← 11 publication-quality plots
├── step8_map_visualization.py   ← Interactive Folium HTML map
├── run_pipeline.py              ← Master runner
│
├── MATLAB
├── markov_analysis.m            ← Full Markov + Bayesian analysis + 7 plots
├── predict_outage.m             ← Interactive prediction engine
│
├── requirements.txt
└── README.md
```

---

## Quick Start

### 1. Install dependencies
```bash
pip install -r requirements.txt
```

### 2. Run full pipeline (first time)
```bash
python run_pipeline.py
```
This will:
- Fetch 2021–2024 weather data from NASA POWER (~2 min)
- Download POSOCO grid demand data
- Classify grid states, build Markov models
- Generate all 11 plots + interactive map
- Run a sample prediction

### 3. Skip data fetching (use cached)
```bash
python run_pipeline.py --skip-fetch
```

### 4. Predict for a specific state and date
```bash
# Python
python run_pipeline.py --predict-only \
  --state "Rajasthan" --date 2024-05-20 --temp 45 --rain 0 --wind 10

# MATLAB
predict_outage('Rajasthan', '2024-05-20', 45, 0, 10, 30)
```

---

## Methodology

### Grid State Classification
Each day is classified into one of 3 states:

| State | Label    | Condition |
|-------|----------|-----------|
| 0     | Normal   | Low load + benign weather |
| 1     | Stressed | High demand or weather stress |
| 2     | Outage   | Extreme stress, likely load-shedding |

Classification uses a **weighted combination**:
```
combined = 0.45 × weather_stress + 0.55 × demand_stress

State 2 (Outage)   : combined ≥ 0.70
State 1 (Stressed) : combined ≥ 0.42
State 0 (Normal)   : combined < 0.42
```

### Markov Chain (Steps 3–6)
- **Global matrix**: from all consecutive day pairs
- **Seasonal matrices**: Summer / Monsoon / Winter separately
- **Prediction**: `S(n) = S(0) × P^n`
- **Steady state**: via eigenvalue decomposition of P

### Bayesian Integration (Novelty)
```
P(Outage | Weather) = P(Weather | Outage) × P(Outage)
                      ─────────────────────────────────
                               P(Weather)

Prior:      Markov steady-state outage probability
Likelihood: Calibrated per season × weather extremity score
```

### Poisson Distribution
- Models **count** of outage days over a forecast window
- λ = posterior_outage_prob × horizon_days

### Exponential Distribution
- Models **duration** of each outage event
- State-specific mean durations calibrated from CEA annual reports

---

## Data Sources

| Source | URL | Description |
|--------|-----|-------------|
| NASA POWER | `power.larc.nasa.gov` | Daily temp, rain, wind (2021–2024) |
| GRID-INDIA/POSOCO | `robbieandrew.github.io/india` | Daily state-level power demand (2013–present) |

The POSOCO source is updated frequently by researcher Robbie Andrew and covers
all Indian states with daily resolution from March 2013 onwards.

---

## Outputs

| File | Description |
|------|-------------|
| `plots/01_transition_heatmaps_all_states.png` | 3×3 matrices for all 6 states |
| `plots/02_seasonal_matrices_[State].png` | Per-state seasonal matrices (6 files) |
| `plots/03_markov_trajectory_all_states.png` | 60-day state probability forecasts |
| `plots/04_outage_timeseries_all_states.png` | Daily Bayesian outage probability |
| `plots/05_weather_vs_outage_scatter.png` | Temperature vs P(Outage) scatter |
| `plots/06_steady_state_distribution.png` | Long-run steady-state bar chart |
| `plots/07_poisson_pmf_all_states.png` | Expected outage count distributions |
| `plots/08_exponential_duration_cdf.png` | Outage duration CDFs |
| `plots/09_bayesian_waterfall.png` | Prior → posterior update by season |
| `plots/10_monthly_outage_heatmap.png` | Calendar heatmap (month × year) |
| `plots/11_seasonal_comparison.png` | Season-wise outage rate comparison |
| `plots/india_power_outage_risk_map.html` | **Interactive map** (open in browser) |
| `plots_matlab/M1_transition_matrices.png` | MATLAB: all-state matrices |
| `plots_matlab/PRED_[State]_[Date].png` | MATLAB: prediction dashboard |

---

## Prediction Output (Example)

```
══════════════════════════════════════════════════════════════
  POWER OUTAGE PREDICTION REPORT
  State : Rajasthan
  Date  : 2024-05-20  (Summer)
  Horizon: 30 days
══════════════════════════════════════════════════════════════

  ── Current Grid Status ──
  Initial state     : Normal

  ── Markov Chain Forecast ──
  P(Outage) Day+1   : 8.20%
  P(Outage) Day+7   : 19.40%
  P(Outage) Day+30  : 24.10%
  Long-run P(Outage): 24.50%

  ── Bayesian Update (Weather Integration) ──
  Weather extremity : 0.88  (45°C, 0mm, 10m/s)
  Prior P(Outage)   : 24.50%
  Posterior P(Out)  : 51.30%  ↑ increased
  Bayes Factor      : 2.340

  ── Poisson Distribution ──
  λ (expected outages/30d): 15.39
  Most likely count : 15
  P(≥1 outage)      : 100.00%

  ── Exponential Duration ──
  Mean duration     : 6.5 hrs
  Median duration   : 4.50 hrs
  P(> 4 hrs)        : 54.19%
══════════════════════════════════════════════════════════════
```
