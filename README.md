# CLIMATE-CHANGE-ANALYSIS-AND-MODELLING

📊 Dataset Description

​Base Mortality & Weather Features (data_dictionary.csv)

​Identifiers & Demographics: ID (unique mortality record ID), zone (Rural vs. Peri_urban), gender, age, deathdate.

​Geospatial Context: latitude, longitude, location (village/area name, primarily across districts such as Iganga, Mayuge, Bugweri, Kamuli, and Mbale in Uganda).

​Point-in-Time Weather: avg_temperature, max_temperature, min_temperature, precipitation.

​Target Variable: is_climate_sensitive (1 = climate-sensitive death, 0 = non-climate-sensitive death).

​Precipitation (CHIRPS Daily): rain_sum_7d, rain_sum_30d, rain_sum_90d (mm), rain_days_30d (days > 1 mm), and max_daily_rain_30d (mm).

​Temperature & Heat Stress (ERA5-Land Daily Aggregated): tavg_7d, tavg_30d, tavg_90d (°C), tmax_30d, tmin_30d (°C), hot_days_30d (days > 35°C), and temp_range_mean_30d (diurnal temperature range in °C).

​Vegetation & Topography (MODIS MOD13Q1 & SRTM): ndvi_30d, ndvi_90d (Normalized Difference Vegetation Index, -1 to 1), elevation (metres above sea level), and slope (degrees).

​🛠️ Machine Learning Workflow

​Exploratory Data Analysis (EDA): Analyze demographic vulnerability (age brackets, rural vs. peri-urban disparities), seasonal mortality trends via deathdate, and spatial clustering.

​Data Cleaning & Preprocessing: Handle missing values, encode categorical features (zone, gender), and extract temporal features (month, season, day of year) from deathdate.

​Feature Engineering: Construct temperature anomalies (short-term 7d vs. 90d baseline), cumulative heat/rainfall stress indices, and interaction terms between age and extreme weather indicators (hot_days_30d, max_daily_rain_30d).

​Model Development & Optimization: Train and compare baseline and gradient-boosted classifiers (Logistic Regression, Random Forest, XGBoost, LightGBM, CatBoost) using stratified cross-validation and hyperparameter tuning.

​Evaluation & Interpretation: Evaluate models using ROC-AUC, Log-Loss, F1-Score, and Precision-Recall metrics, supported by SHAP feature importance analysis to explain environmental and demographic drivers.

​🚀 Expected Deliverables

​Well-documented Jupyter Notebook covering the complete end-to-end pipeline.

​Visual narratives highlighting spatial, seasonal, and environmental risk patterns.

​Comparative model evaluation table and justification of final model selection.

​Actionable public health recommendations for climate-resilient interventions.
