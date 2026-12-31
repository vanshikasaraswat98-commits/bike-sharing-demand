# Bike-Sharing Demand Analysis & Forecasting

Predicting hourly bike rentals in Washington, D.C. using historical ridership, calendar patterns, and weather data, complete with an interactive Streamlit operations dashboard.

## Dataset
* **Source:** Bike Sharing Dataset, UCI Machine Learning Repository (ID 275)
* **Citation:** Fanaee-T, H. (2013). Bike Sharing [Dataset]. UCI Machine Learning Repository. https://doi.org
* **Coverage:** 17,379 hourly records across 731 days (2011-2012) from Capital Bikeshare.

## Project Structure
* `notebooks/bike_analysis.ipynb` - Data cleaning, exploratory data analysis, model training, and error analysis.
* `bikes_clean.csv` - Cleaned dataset with decoded labels, real weather units (C, %), and timestamp features.
* `bike_model.joblib` - Trained Random Forest regression model.
* `app.py` - Interactive Streamlit dashboard and "what-if" hourly demand predictor.
* `requirements.txt` - Python dependencies.

## How to Run Locally
```bash
pip install -r requirements.txt
streamlit run app.py
```

## Key Findings
* **Strong Growth:** Total rentals grew by **+64.9%** from 2011 (1,243,103 rides) to 2012 (2,049,576 rides), averaging **4,504 rides per day**.
* **Two Distinct Rider Rhythms:** Working days show sharp commuter peaks at **8:00 AM** and **5:00 PM-6:00 PM** driven by registered members (81.2% of rides), while weekends show a broad afternoon peak (**12:00 PM-4:00 PM**) driven heavily by casual riders.
* **Weather Sensitivity:** Clear weather averages ~205 rides/hour compared to ~112 rides/hour during light rain or snow (~45% drop).

## Model Performance (Test Set: Sep-Dec 2012)
* **Baseline (Historical Hourly Average):** Evaluated as benchmark.
* **Linear Regression (One-Hot Encoded):** Captures linear weather and time trends.
* **Random Forest Regressor (Selected Model):** Best overall accuracy by capturing non-linear interactions between hour of day, working days, and temperature.

## Limitations
* Data reflects 2011-2012 in a single city (Washington, D.C.) and lacks station-level origin/destination coordinates.
* 165 hours are missing from the 2-year timeline due to system downtime or zero-rental gaps.
