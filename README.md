# Air Quality and Weather Analysis Across India

Exploratory data analysis of air pollutant and weather data from monitoring stations across India, **March to August 2026**.

## Objective

- Identify which pollutants have the highest readings
- Compare pollution across states and cities
- See how readings change from month to month
- Explore how temperature, humidity and wind speed relate to pollution

## Dataset

The data files are too large to store in this repository. Both are available in one Google Drive folder:

**📂 Access the datasets:** https://drive.google.com/drive/folders/1Om0Sago-TQ-SJz6zsoaL1PThrHZ6lcpy

- `merged_aqi_weather_data.csv` : original data (850,024 rows, 15 columns)
- `cleaned_aqi_weather_data.csv` : cleaned data (657,677 rows, 15 columns)

The cleaned data covers 32 states and union territories and 7 pollutants: PM2.5, PM10, NO2, SO2, CO, NH3 and Ozone.

| Column | Description |
|---|---|
| `last_update` | Date of the reading |
| `station`, `city`, `state` | Location of the monitoring station |
| `latitude`, `longitude` | Station coordinates |
| `pollutant_id` | Pollutant measured |
| `min_value`, `max_value`, `avg_value` | Pollutant sub-index readings |
| `temperature` | Air temperature (°C) |
| `humidity` | Relative humidity (%) |
| `wind_speed`, `wind_direction` | Wind speed and direction (degrees) |
| `Pollutant_Reading_Category` | Good to Severe, based on `avg_value` (cleaned data only) |

The original data also has a `country` column, which was removed during cleaning.

## Tools Used

Python, Jupyter Notebook, pandas, NumPy, Matplotlib, Seaborn and Plotly.

## Data Cleaning

- Converted dates and standardised station and state names
- Removed exact duplicates and repeated station, date and pollutant records
- Dropped rows without pollutant values and rows with invalid min/average/max values
- Filled missing weather values from the nearest station with data for the same date
- Kept outliers, since they can be real high-pollution readings
- Added a category column for each pollutant reading

## Analysis

Univariate, bivariate and multivariate analysis using summary tables, count and bar plots, histograms, pie and box plots, scatter and regression plots, line plots, a correlation heatmap and a station map.

## Key Insights

- PM10 and PM2.5 are the main pollutants, with median readings of 70 and 48.
- Delhi (133.91) and Himachal Pradesh (128.74) have the highest average PM10. Himachal Pradesh has only one station.
- Haryana has the highest median PM2.5 (93) among states.
- Khora, Uttar Pradesh has the highest average PM2.5 among cities (185.52).
- Median PM10 fell from 88 in March to 53 in August, and PM2.5 from 64 to 36.
- PM10 tends to be lower on humid days (r = -0.46).

## Recommendations

- Prioritise particulate control in Delhi, Haryana and Uttar Pradesh hotspots.
- Strengthen control measures before and during the drier months.
- Investigate local emission sources in high-PM2.5 cities.
- Add monitoring stations in states with very few.

## Limitations

- Only six months of data, so the other months, including winter, are not covered.
- Some weather values were filled from distant stations (up to 1216 km).
- No rainfall, traffic or industrial emission data.
- Uneven station coverage across states.
- Some repeated records had different values and only one was kept, especially affecting Meghalaya.
- Readings are pollutant sub-indices, not overall station AQI.
- The results show relationships, not causes.

## Conclusion

PM10 and PM2.5 are the most prominent pollutants in the period studied. Pollution levels differ clearly between locations. Particulate levels were lower in August than in March and tended to be lower on humid days, although weather alone does not explain the variation.


## Author

**Devika DU**
