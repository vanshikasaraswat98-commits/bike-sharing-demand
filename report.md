# Bike-Sharing Demand Analysis & Forecasting Report

## 1. Executive Summary
This report analyzes two years of hourly Capital Bikeshare data (2011-2012) to prevent empty or full docking stations, schedule maintenance, and grow memberships. Ridership grew 64.9% year-over-year and splits into sharp weekday commuter peaks (registered members) and broad weekend afternoon peaks (casual riders). Using a time-based split, our Random Forest model outperforms both the baseline and Linear Regression.

## 2. Data & Preparation
- Source: UCI Machine Learning Repository (Dataset ID 275; Fanaee-T, 2013), 17,379 hourly records across 2011-2012.
- Cleaning: Created datetime timestamps, mapped numeric codes to labels, converted weather values to real units (C, %, km/h), and confirmed zero missing cells and cnt = casual + registered.
- Data Quality: Audited against 17,544 expected hours and identified 165 missing hours (e.g., Hurricane Sandy and system downtime).

## 3. Demand Patterns
- Growth & Scale: 3,292,679 total rides (4,504/day average), growing +64.9% from 2011 to 2012. Registered riders account for 81.2% of trips; casual riders account for 18.8%.
- Daily Rhythm: Working days peak at 8:00 AM and 5:00 PM; weekends peak broadly from 12:00 PM to 4:00 PM.
- Weather: Light rain/snow drops hourly rides by ~45% compared to clear weather.

## 4. Forecasting Model & Error Analysis
- Split & Features: Excluded casual, registered, instant, and dteday to prevent leakage. Trained on Jan 2011-Aug 2012 and tested on Sep-Dec 2012.
- Performance: Random Forest achieved the lowest MAE and RMSE and highest R2 by capturing non-linear hour and workingday interactions.
- Error Analysis: Largest errors occurred on Black Friday (Nov 23, 2012) and Christmas Eve (Dec 24, 2012), which were coded as regular working days (workingday=1) despite reduced commuter traffic.

## 5. Recommendations
1. Proactive Rebalancing: Stock residential stations at 6:00-7:30 AM and office districts at 3:30-4:30 PM on working days.
2. Off-Peak Maintenance: Schedule repairs between 1:00 AM and 5:00 AM or during forecasted rain windows.
3. Weekend Membership Promos: Offer discounted first-month membership credits to casual riders on sunny Saturday and Sunday afternoons.

## 6. Limitations & Next Steps
- Limitations: 2011-2012 single-city data without station-level origin/destination coordinates.
- Next Steps: Add a bridge-holiday flag (Black Friday/Christmas Eve), test gradient boosting, and connect live weather APIs.
