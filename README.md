# 🌏 Air Quality and Weather Analysis Across India
   **March – August 2026 | Devika DU**

## 📌 Project Overview

Air pollution is one of the major environmental challenges affecting human health and the environment. This project analyses air quality and weather data from monitoring stations across India. Using Python, it cleans and explores the data to identify pollution patterns, compare regions and understand how weather conditions relate to air quality.

## ❓ Why This Project

I wanted to find out which pollutants are highest, which places are most affected, how pollution changes over time and how it is linked with weather.

## 🎯 Objectives

- Identify the pollutants with the highest readings
- Compare pollution levels across states and cities
- Study monthly changes in pollutant readings
- Explore the relationship of temperature, humidity and wind speed with pollution
- Give recommendations based on the findings

## 📂 Dataset

**📂 Access the datasets:** https://drive.google.com/drive/folders/1Om0Sago-TQ-SJz6zsoaL1PThrHZ6lcpy

- `merged_aqi_weather_data.csv` : original data (850,024 rows, 15 columns)
- `cleaned_aqi_weather_data.csv` : cleaned data (657,677 rows, 15 columns)

The data covers 32 states and union territories.

### Column Description

| Column | Description |
|---|---|
| `last_update` | Date when the air quality and weather data was updated |
| `station` | Name of the air quality monitoring station |
| `city` | City where the station is located |
| `state` | State where the station is located |
| `country` | Country of the station (removed during cleaning) |
| `latitude` | Latitude of the station |
| `longitude` | Longitude of the station |
| `pollutant_id` | Pollutant measured: PM2.5, PM10, CO, NO2, SO2, NH3 or OZONE |
| `min_value` | Minimum recorded value of the pollutant (sub-index) |
| `max_value` | Maximum recorded value of the pollutant (sub-index) |
| `avg_value` | Average recorded value of the pollutant (sub-index) |
| `temperature` | Air temperature in °C |
| `humidity` | Relative humidity (%) |
| `wind_speed` | Speed of the wind |
| `wind_direction` | Direction the wind blows from, in degrees |
| `Pollutant_Reading_Category` | Good to Severe category of each reading (added during cleaning) |

## 🔄 Project Workflow

1. Data loading and initial inspection
2. Data cleaning and preparation
3. Univariate analysis
4. Bivariate analysis
5. Multivariate analysis
6. Insights, recommendations and conclusion

## 🛠️ Tools Used

Python, Jupyter Notebook, pandas, NumPy, Matplotlib, Seaborn and Plotly.

## 🧹 Data Cleaning

- Converted dates and standardised station and state names
- Removed exact duplicates and repeated station, date and pollutant records
- Dropped rows without pollutant values and rows with invalid min/average/max values
- Filled missing weather values from the nearest station with data for the same date
- Kept outliers, since they can be real high-pollution readings
- Added a category column for each pollutant reading

## 📊 Analysis

Univariate, bivariate and multivariate analysis using summary tables, count and bar plots, histograms, pie and box plots, scatter and regression plots, line plots, a correlation heatmap and a station map.

## 💡 Key Insights

- PM10 and PM2.5 are the main pollutants, with median readings of 70 and 48.
- Delhi (133.91) and Himachal Pradesh (128.74) have the highest average PM10. Himachal Pradesh has only one station.
- Haryana has the highest median PM2.5 (93) among states.
- Khora, Uttar Pradesh has the highest average PM2.5 among cities (185.52).
- Median PM10 fell from 88 in March to 53 in August, and PM2.5 from 64 to 36.
- PM10 tends to be lower on humid days (r = -0.46).

## ✅ Recommendations

- Prioritise particulate control in Delhi, Haryana and Uttar Pradesh hotspots.
- Strengthen control measures before and during the drier months.
- Investigate local emission sources in high-PM2.5 cities.
- Add monitoring stations in states with very few.

## ⚠️ Limitations

- Only six months of data, so the other months, including winter, are not covered.
- Some weather values were filled from distant stations (up to 1216 km).
- No rainfall, traffic or industrial emission data.
- Uneven station coverage across states.
- Some repeated records had different values and only one was kept, especially affecting Meghalaya.
- Readings are pollutant sub-indices, not overall station AQI.
- The results show relationships, not causes.

## 🏁 Conclusion

PM10 and PM2.5 are the most prominent pollutants in the period studied. Pollution levels differ clearly between locations. Particulate levels were lower in August than in March and tended to be lower on humid days, although weather alone does not explain the variation.

## ▶️ How to Run

1. Clone or download this repository.
2. Download `merged_aqi_weather_data.csv` and place it in the same folder as the notebook.
3. Install the libraries:
   ```bash
   pip install numpy pandas matplotlib seaborn plotly notebook
   ```
4. Open `Air_Quality_and_Weather_Analysis_Across_India.ipynb`.
5. In the data loading cell, use `df = pd.read_csv("merged_aqi_weather_data.csv")`.
6. Select **Kernel → Restart & Run All**.

## 👩‍💻 Author

**Devika DU**


