# 🌫️ Air Quality & Health Risk Analyzer

Analyzes AQI (Air Quality Index) data to classify health risk levels and visualize pollution trends across a full year.

## What it does

- Classifies daily AQI readings into WHO/EPA health risk categories (Good → Hazardous)
- Visualizes yearly trends, monthly averages, and value distribution
- Flags dangerous days (AQI > 200) and exports a clean report
- Works with simulated data out of the box — or plug in real data from OpenAQ

## Output

![AQI Dashboard](sample_data/aqi_dashboard.png)

## Getting Started

```bash
pip install -r requirements.txt
jupyter notebook air_quality_analysis.ipynb
```

## Using Real Data

Replace the simulated data section with a CSV from [OpenAQ](https://openaq.org/) or [CPCB India](https://cpcb.nic.in/):

```python
df = pd.read_csv('your_city_aqi.csv')   # needs 'date' and 'aqi' columns
```

## Sample Data

`sample_data/aqi_sample.csv` — 365 days of simulated AQI for a Indian metro city with realistic seasonal patterns (higher pollution in winter, cleaner during monsoon).

## AQI Categories Used

| AQI Range | Category |
|-----------|----------|
| 0–50 | Good |
| 51–100 | Moderate |
| 101–150 | Unhealthy for Sensitive Groups |
| 151–200 | Unhealthy |
| 201–300 | Very Unhealthy |
| 300+ | Hazardous |

## Possible Extensions

- Connect to OpenAQ API for live city data
- Multi-city comparison
- Next-day AQI forecasting with ARIMA/LSTM
- Map visualization with `folium`
