# Exploring the Correlation Between Temperature and Ozone Pollution: A Case Study of Hong Kong (2020–2024)

## Dataset Overview

This project uses two official open datasets from Hong Kong (2020–2024, 5 calendar years):

| File | Source | Content |
|---|---|---|
| `CLMMAXT_HKO_2020.csv` – `CLMMAXT_HKO_2024.csv` | Hong Kong Observatory (HKO) | Daily maximum temperature (°C), with year/month/day and value columns |
| `air_daily.csv` | Hong Kong Environmental Protection Department (EPD) Air Quality Monitoring Network | Daily pollutant concentrations (O3, PM2.5, NO2, etc.) recorded at monitoring stations across Hong Kong |

- Temperature files use a wide-table layout with 2 header comment rows (loaded with `skiprows=2`).
- The air-quality file contains several metadata lines before the real header; the code locates the line containing `DATE,POLLUTANT` automatically.
- **18 monitoring stations** are included in `air_daily.csv`: SHATIN, TSUEN WAN, CENTRAL, EASTERN, KWUN TONG, TUEN MUN, TUNG CHUNG, SHAM SHUI PO, SOUTHERN, YUEN LONG, CENTRAL/WESTERN, NORTH, KWAI CHUNG, TAP MUN, TSEUNG KWAN O, TAI PO, MONG KOK, CAUSEWAY BAY.
- **Note on Plot 1:** The Folium spatial heatmap only visualizes **12 stations** that have coordinates defined in `stations_coords`. The remaining **6 stations** — EASTERN, SHAM SHUI PO, SOUTHERN, CENTRAL/WESTERN, NORTH, and KWAI CHUNG — are **not displayed on the map** but **are included in the data preprocessing and subsequent statistical analyses (Plots 2–11)**. Daily pollutant averages are calculated across the available monitoring stations.

## Where to Place the Dataset

Put all data files in a single directory, for example:

```text
data/
├── CLMMAXT_HKO_2020.csv
├── CLMMAXT_HKO_2021.csv
├── CLMMAXT_HKO_2022.csv
├── CLMMAXT_HKO_2023.csv
├── CLMMAXT_HKO_2024.csv
└── air_daily.csv
```

Then update the path variable at the top of the notebook:

```python
base_path = './data/'
```

*(The original value `/kaggle/input/...` is a Kaggle-only path and will not work locally.)*

## Required Packages

```bash
pip install pandas numpy matplotlib seaborn scipy pygam folium
```

- `pygam` — fits the GAM non-linear model (Plot 9)
- `folium` — renders the Hong Kong O3 spatial heatmap (Plot 1)
- `scipy` — runs the Mann-Whitney U non-parametric test (Plot 4)

## How to Run

1. Open `cisc7204-class-f-team-01-code.ipynb` in Jupyter Notebook / JupyterLab.
2. Run all cells from top to bottom (**Run All**).
3. After execution, the following output files are generated in the current working directory:
   - `01_Folium_Map_O3.html` — interactive map
   - `02_Line_Temp_O3.png` to `11_Area_Smoothed_O3.png` — 10 static figures
4. The console prints: missing-value summary, Mann-Whitney U test result, and the GAM peak temperature.

## Analysis Structure

- **ACT 1 — Challenge the Intuition**: spatial heatmap → monthly trend → correlation heatmap → heatwave vs. normal-day O3 distribution (with Mann-Whitney U test).
- **ACT 2 — Uncover the Pattern**: seasonal boxplot → seasonal temperature-O3 scatter → temperature lag correlation → pie chart of seasonal exceedance-day share.
- **ACT 3 — Reveal the Mechanism**: GAM non-linear fit to locate the peak temperature → temperature/O3/NO2 monthly multi-line chart explaining the NOx titration effect → 30-day moving-average area chart.

## GitHub URL

https://github.com/cheng-zhaoyi/cisc7204-Class_F--Team_01