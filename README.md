# Lahore Air Quality Investigation (2019–2024)

**Who is responsible for one of the world's worst air pollution crises — and are current interventions working?**

Lahore consistently ranks among the most polluted cities on earth. This project investigates the environmental and structural drivers of that crisis using satellite imagery, ground-based monitoring data, and transportation records. Rather than accepting official narratives at face value, we interrogate the data to ask what is actually driving pollution, which emission sources bear the greatest responsibility, and whether policy responses are making any measurable difference.

The findings are publicly accessible via a live interactive dashboard: **[lahore-aqi.streamlit.app](https://lahore-aqi.streamlit.app/)**

---

## Authors

**Khushan Shahad**
University of Chicago — Harris School of Public Policy
GitHub: [khushanshahad](https://github.com/khushanshahad)

**Mustafa Siddiqi**
University of Chicago — Harris School of Public Policy
GitHub: [mustafansiddiqi](https://github.com/mustafansiddiqi)

---

## What We Found

**Pollution spikes are seasonal and severe — but fuel consumption doesn't explain them.**
PM2.5 levels surge every winter (November–February), pointing to agricultural burning and atmospheric inversions as major drivers — factors that current vehicle-focused policy interventions do not adequately address.

**Heavy vehicles are disproportionately responsible.**
Motorcycles dominate Lahore's vehicle fleet in number, but trucks and buses emit dramatically more pollution per kilometre. Emission reduction strategies focused on motorcycles are likely misallocating regulatory attention.

**Economic activity has grown steadily — but pollution spikes do not track it.**
Nighttime satellite light data (a proxy for urban economic activity) shows modest, stable growth. The mismatch between economic indicators and pollution spikes suggests industrial or agricultural sources, not general economic activity, are driving the worst episodes.

**Current interventions show no clear impact in the data.**
Across the five-year period analysed, no sustained downward trend in PM2.5 is detectable, raising serious questions about the effectiveness of existing policy responses.

---

## Data Sources & Methods

This investigation integrates five publicly available datasets, processed and merged into a unified monthly panel.

### Ground-Level Air Quality
- **Source:** Pakistan Air Quality Initiative (PAQI) via [aqicn.org](https://aqicn.org/)
- **Coverage:** Hourly PM2.5 readings across Lahore monitoring stations, 2019–2024
- **Processing:** Raw hourly data cleaned, invalid timestamps removed, aggregated to monthly station averages, then city-level means

### Satellite Nighttime Lights (Economic Activity Proxy)
- **Source:** NASA/NOAA VIIRS Day/Night Band (VNP46A2) via Google Earth Engine
- **Purpose:** Tracks urban economic activity and energy use as a structural driver of pollution
- **Processing:** Monthly mean radiance extracted over Lahore bounding box, exported as time series and PNG map layers

### Satellite Vegetation Index (Environmental Change Proxy)
- **Source:** MODIS MOD13Q1 NDVI via Google Earth Engine / [LPDAAC](https://lpdaac.usgs.gov/)
- **Purpose:** Monitors urban green space loss, which correlates with dust and heat-driven pollution
- **Processing:** Monthly NDVI averaged across Lahore, scaled by MODIS factor (×0.0001)

### Vehicle Registration Records
- **Source:** Punjab Excise & Taxation Department
- **Purpose:** Establishes fleet composition and emission responsibility by vehicle type
- **Processing:** Cleaned and reshaped; emission intensity estimates (g/km) applied per vehicle category to produce aggregate emission indicators

### Fuel Consumption Data
- **Source:** Energy Institute Statistical Review of World Energy
- **Purpose:** National-level fuel usage trends as a cross-check on transportation emission estimates
- **Processing:** Annual figures disaggregated to monthly estimates; Lahore's share approximated from vehicle registration proportions

All datasets are merged into a single panel: `lahore_monthly_panel.csv`

---

## Reproducibility

All analytical steps are documented and version-controlled. Suppression thresholds, exclusion criteria, and methodological assumptions are recorded in the codebase to ensure transparency and independent verification.

```
lahore-air-quality/
├── code/
│   ├── app.py               # Streamlit public dashboard
│   ├── preprocessing.py     # Data pipeline
│   └── analysis.ipynb       # Exploratory analysis and visualisations
├── data/
│   ├── lahore_monthly_panel.csv
│   ├── PAQI_lahore_hourly_pm25_2019_2024.csv
│   ├── motor_vehicles_subset_tidy.csv
│   └── satellite_images/
│       ├── viirs/
│       └── ndvi/
└── README.md
```

---

## Interactive Dashboard

The public dashboard at **[lahore-aqi.streamlit.app](https://lahore-aqi.streamlit.app/)** allows users to:

- Explore monthly PM2.5 trends across monitoring stations
- Toggle between NDVI and nighttime light satellite layers
- Examine vehicle fleet composition and emissions by type
- Compare pollution trends against economic and environmental indicators

---

## Technology Stack

Python · Pandas · Altair · Google Earth Engine · Streamlit · QGIS
