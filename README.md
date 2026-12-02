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

1. Open JupyterLab.
2. Run all cells from top to bottom (**Run All**).
3. After execution, the following output files are generated in the current working directory:
   - `01_Folium_Map_O3.html` — interactive map
   - `02_Line_Temp_O3.png` to `11_Area_Smoothed_O3.png` — 10 static figures
4. The console prints: missing-value summary, Mann-Whitney U test result, and the GAM peak temperature.

## Analysis Structure

- **ACT 1 — Challenge the Intuition**: spatial heatmap → monthly trend → correlation heatmap → heatwave vs. normal-day O3 distribution (with Mann-Whitney U test).
- **ACT 2 — Uncover the Pattern**: seasonal boxplot → seasonal temperature-O3 scatter → temperature lag correlation → pie chart of seasonal exceedance-day share.
- **ACT 3 — Reveal the Mechanism**: GAM non-linear fit to locate the peak temperature → temperature/O3/NO2 monthly multi-line chart explaining the NOx titration effect → 30-day moving-average area chart.

---
permalink: /
---
# Data Science Portfolio
**Name**: Fei Yuxin
**Student ID**: MC663216

## About Me
I am a student studying data science at the University of Macau. I am learning to clean datasets, perform exploratory data analysis, build statistical models and create data visualizations with Python. I hope to turn raw data into understandable insights and keep improving my coding and analytical skills.

## Technical Skills
- Programming: Python (Pandas, NumPy, Matplotlib, Seaborn)
- Tools: Jupyter Notebook, GitHub
- Analysis: Data cleaning, exploratory analysis, data visualization, PCA, statistical hypothesis testing, GAM modelling


**Visualization & Findings**:
I generated spatial maps, time-series charts, correlation heatmaps, violin plots, boxplots and GAM models to examine the relationship between temperature and ozone concentration. The results reveal a non-linear relationship between temperature and ozone. Ozone concentration peaks around 25.21°C. Spatial distribution shows Tap Mun has the highest ozone level. Seasonal patterns exist, with autumn accounting for the largest share of ozone exceedance days. The Mann-Whitney U test confirms ozone levels are significantly different between heatwave days and normal days.

![Spatial Heatmap of Average Ozone (O3) Concentration in Hong Kong](images/01_Folium_Map_O3.jpg)
*Figure 1: Spatial Heatmap of Average Ozone (O3) Concentration in Hong Kong*

![Monthly Trend of Temperature vs Ozone (2020-2024)](images/02_Line_Temp_O3.png)
*Figure 2: Monthly Trend of Temperature vs Ozone (2020-2024)*

![Heatmap: Correlation between Temp, O3 and PM2.5](images/03_Correlation_Heatmap.png)
*Figure 3: Heatmap: Correlation between Temp, O3 and PM2.5*

![Violin Plot: Ozone Distribution on Heatwave vs Normal Days](images/04_Violin_Heatwave_03.jpg)
*Figure 4: Violin Plot: Ozone Distribution on Heatwave vs Normal Days*

![Boxplot: Ozone Distribution by Season](images/05_Boxplot_Season_O3.png)
*Figure 5: Boxplot: Ozone Distribution by Season*

![Seasonal Scatter Plots of Temperature to Ozone Relationship](images/06_Season_O3_Scatter.png)
*Figure 6: Seasonal Scatter Plots of Temperature to Ozone Relationship*

![Seasonal Lag Correlation between Temperature and Ozone](images/07_Seasonal_Lag_Correlation.png)
*Figure 7: Seasonal Lag Correlation between Temperature and Ozone*

![Proportion of Ozone Exceedance Days (>70 µg/m³) by Season](images/08_Pie_Exceedance_Seanson.png)
*Figure 8: Proportion of Ozone Exceedance Days (>70 µg/m³) by Season*

![Non-linear Relationship: Max Temperature vs Ozone (GAM Fit)](images/09_GAM_Nonlinear_Fit.jpg)
*Figure 9: Non-linear Relationship: Max Temperature vs Ozone (GAM Fit)*

![Monthly Trends: Temperature vs O3 vs NO2 (NOx titration effect)](images/10_Monthly_Temp_O3_NO2.png)
*Figure 10: Monthly Trends: Temperature vs O3 vs NO2 (NOx titration effect)*

**Project Repository Link**: https://github.com/fyx522/data-science-project
**Status**: Completed

---
### Small Practice Collection (Optional)
These are my weekly coding exercises for the course, including data manipulation and plotting practice.
Status: Completed
