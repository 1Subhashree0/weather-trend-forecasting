# Weather Trend Forecasting

Analysis and forecasting of global weather data using the [Global Weather Repository](https://www.kaggle.com/datasets/nelgiriyewithana/global-weather-repository) dataset from Kaggle. This project was completed as the Data Scientist tech assessment for **PM Accelerator**, covering both the **Basic** and **Advanced** requirements.

## PM Accelerator Mission

> By making industry-leading tools and education available to individuals from all backgrounds, we level the playing field for future PM leaders. This is the PM Accelerator motto, as we grant aspiring and experienced PMs what they need most – Access. We introduce you to industry leaders, surround you with the right PM ecosystem, and discover the new world of AI product management skills.
>
> — [PM Accelerator](https://www.pmaccelerator.io/about-us)

---

## Contents
- [Project structure](#project-structure)
- [How to run](#how-to-run)
- [Methodology](#methodology)
- [Key results](#key-results)
- [Limitations](#limitations)

## Project structure

```
weather-trend-forecasting/
├── data/                              # not included: download the CSV from Kaggle (see below)
├── notebooks/
│   ├── 01_cleaning_eda.ipynb          # data cleaning, outliers, normalisation, EDA, anomaly detection
│   ├── 02_forecasting.ipynb           # basic model, multiple models, ensemble, 7-day forecast
│   └── 03_advanced_analysis.ipynb     # climate, air quality, feature importance, spatial, geography
├── reports/
│   └── world_temperature_map.html     # interactive world map (open in a browser)
├── requirements.txt
└── README.md
```

## How to run

1. **Clone the repository**
   ```bash
   git clone https://github.com/1Subhashree0/weather-trend-forecasting.git
   cd weather-trend-forecasting
   ```
2. **Install the libraries** (Python 3.10+)
   ```bash
   pip install -r requirements.txt
   ```
3. **Download the data.** Download `GlobalWeatherRepository.csv` from the [Kaggle dataset page](https://www.kaggle.com/datasets/nelgiriyewithana/global-weather-repository) and place it in the `data/` folder. The dataset is updated daily; this analysis uses data from **16 May 2024 to 13 Oct 2026** (170,928 rows). A newer download will contain more days, so some numbers may differ slightly.
4. **Run the notebooks in order** (each one depends on the previous):
   ```bash
   jupyter notebook
   ```
   `01_cleaning_eda` → `02_forecasting` → `03_advanced_analysis`.
   Notebook 01 saves `data/weather_clean.csv`, which the other two notebooks load.

## Methodology

### 1. Data cleaning (notebook 01)
- **No duplicates or NaNs, but hidden problems.** Missing pollutant readings were stored as `-9999` placeholders; these and other negative pollutant values were converted to missing.
- **Physically impossible readings** were set to missing: temperature above 57 °C (one reading of 79.3 °C in Fiji), pressure outside 870–1085 mb (values up to 3,006 mb), wind above 200 kph (values up to 2,963 kph).
- **Geocoding errors and translated country names** (e.g. "Beirut" at coordinates in Poland, "火鸡" for Turkey) were removed by keeping only locations and countries with at least 100 readings: 1,066 rows (0.6%) removed. Final: 186 countries, 208 locations, 169,862 rows.
- Missing values were filled by **interpolation within each city over time**, rather than dropping rows, to keep each city's time series continuous.
- **Outliers (IQR method)** were kept: they are real extreme weather (cold winter capitals, storms, pollution episodes). IQR proved unsuitable for precipitation, because 67% of readings have zero rain.
- **Normalisation** with `StandardScaler` (mean 0, standard deviation 1).

### 2. Exploratory data analysis (notebook 01)
Global temperature and precipitation trends over time, seasons by hemisphere, distributions, country comparisons and a correlation heatmap.

### 3. Anomaly detection (notebook 01)
**Isolation Forest** on seven weather and air-quality variables flagged 1,699 readings (1%). Anomalies are mostly storms and pollution episodes, concentrated in Kuwait and Saudi Arabia (dust storms), India and China (air pollution), Chile (Santiago smog) and Iceland and Canada (winter storms).

### 4. Forecasting (notebook 02)
- **Target:** the global daily average temperature, built from `last_updated` (cities averaged per day).
- **Data issue found:** 17 Aug 2026 is a corrupted batch (the median city changed by ~8 °C that day and returned to normal the next). It was detected with a day-to-day consistency check and removed.
- **Features:** lags (1, 2, 7 days), rolling means (7, 30 days), and day of year as sine/cosine. All features use only past values.
- **Split:** time-ordered, with the last 90 days (16 Jul – 13 Oct 2026) as the test set.
- **Models:** naive baseline, Linear Regression (basic); ARIMA (order chosen by AIC), Random Forest, Gradient Boosting and an averaging ensemble (advanced).
- **Metrics:** MAE, RMSE, MAPE, R².
- Evaluated at two horizons: **1 day ahead** and **7 days ahead**.

### 5. Advanced analyses (notebook 03)
- **Climate analysis:** seasonal cycles by continent, temperature and seasonal swing vs distance from the equator, climate zones by latitude.
- **Environmental impact:** Spearman correlations between six pollutants and weather variables; PM2.5 vs wind and rain; ozone vs UV; most polluted countries.
- **Feature importance** for temperature with three techniques: Random Forest impurity importance, permutation importance, and standardised linear regression coefficients.
- **Spatial analysis:** city-level maps of temperature, rainfall and PM2.5, plus an interactive country map.
- **Geographical patterns:** comparisons across six continents (continents derived from the `timezone` column).

## Key results

### Forecasting

| Model | MAE 1-day (°C) | R² 1-day | MAE 7-day (°C) | R² 7-day |
|---|---|---|---|---|
| Linear Regression | **0.250** | **0.921** | **0.382** | **0.822** |
| Ensemble (average) | 0.251 | 0.919 | 0.464 | 0.745 |
| Naive baseline | 0.260 | 0.912 | 0.510 | 0.687 |
| ARIMA (1,0,0) | 0.262 | 0.911 | – | – |
| Gradient Boosting | 0.277 | 0.907 | 0.519 | 0.696 |
| Random Forest | 0.278 | 0.905 | 0.802 | 0.329 |

- **One day ahead,** all models are within ~0.03 °C of each other: global temperature barely changes overnight, so "same as yesterday" is a strong baseline.
- **Seven days ahead,** Linear Regression is **~25% more accurate than the naive forecast**. Random Forest relies mostly on the value from 7 days earlier and is consistently too warm (+0.75 °C) during the autumn cooling period, while Linear Regression uses the seasonal terms to anticipate the cooling (bias −0.09 °C).
- The averaging ensemble beat most of its members, but not the best one: averaging helps only when the members are similarly good.

### Main findings
- **Measurement time matters.** All cities are measured at the same moment worldwide, so the Americas are measured around 3–4 am local time (~80% at night) and Asia around 2 pm. This makes the Americas look cooler, more humid and calmer than their daily average.
- **Distance from the equator explains most of the climate:** it correlates −0.77 with average temperature and +0.81 with seasonal swing, and it is the top feature in all three feature-importance methods.
- **The hottest places are in the Middle East, not on the equator,** and the subtropical belt (23.5–35°) is the driest zone.
- **Wind and rain clean the air:** median PM2.5 is ~35% lower in strong wind and ~37% lower when it rains. Ozone rises with UV.
- **Most polluted countries:** Saudi Arabia, China, India, Kuwait and Chile (two causes: desert dust and industry/traffic). These match the countries flagged by anomaly detection.

## Limitations
- About 2.5 years of data: enough for seasonal patterns, not for long-term climate trends.
- Each country is represented by one location (e.g. the USA by Washington Harbor in Washington State), which may not reflect the whole country.
- Forecasting targets one global average series, and the test period covers a single season.
- Pollution–weather relationships are correlations, not proof of cause.

## Demo video
https://drive.google.com/drive/folders/1yLAu62tzqVe0yRBqYXBOvcoQcVRebfw4?usp=drive_link

## Author
Subhashree Thapa
