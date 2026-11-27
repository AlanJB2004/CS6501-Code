Machine Learning Submission - SmartBay pCO2 Prediction
====================================================

OVERVIEW
This project investigates prediction of pCO2 measurements using SmartBay
sensor data. It compares regression models with time-based interpolation
for simulated one-week measurement outages, and examines the effects of
input feature selection and temporal lag features.

GITHUB LINK
https://github.com/AlanJB2004/CS6501-Code

FILES
Data Cleaner.ipynb
    Cleans the original SmartBay datasets. It handles missing readings,
    quality-control flags, an alternative oxygen sensor, and periods
    affected by pCO2 sensor resets.

Learners.ipynb
    Creates simulated weekly outages and evaluates linear regression,
    random forest, gradient boosting, and interpolation. Includes model
    optimisation, error metrics, and prediction plots.

Features.ipynb
    Tests the contribution of the original sensor and time features,
    and investigates adding pressure, chlorophyll, and turbidity.

Temporal Lag.ipynb
    Tests additional sensor measurements from exactly 1 and 6 hours
    earlier, and evaluates both predictive accuracy and data coverage.

clean_data.csv
    Cleaned dataset used by Learners.ipynb, Features.ipynb, and
    Temporal Lag.ipynb.

virtual_sensor_data.csv
    Cleaned dataset used by Features.ipynb for the purpose of investigating the fallback virtual sensor.

smartbay_obs_15min_mean_FULL.csv
smartbay_obs_1min_measurements_FULL.csv
    Original SmartBay datasets used by Data Cleaner.ipynb.

EXECUTION
1. Keep all notebooks and CSV files in the same directory.
2. Since clean_data.csv is included, Learners.ipynb, Features.ipynb,
   and Temporal Lag.ipynb can be run independently; Data Cleaner.ipynb
   does not need to be rerun first.

CLEANED DATA EXPORT
The final CSV export command in Data Cleaner.ipynb is intentionally
commented out because clean_data.csv is already included in the
submission.
