# EV Charging Analytics

## Project Overview
EV Charging Analytics is a data analytics and machine learning project designed to analyze electric vehicle charging sessions, understand charging patterns, monitor energy consumption and revenue, identify unusual charging activities, and predict future charging demand.

The project uses Python, SQL, Machine Learning, and Power BI to transform raw charging data into meaningful insights through analysis and interactive dashboards.

## Objectives
- Analyze EV charging session data.
- Understand energy consumption and revenue patterns.
- Identify peak charging hours and popular charging stations.
- Compare charging activity across platforms and weekdays.
- Detect unusual charging sessions using anomaly detection.
- Predict future charging demand using Machine Learning.
- Present insights through an interactive Power BI dashboard.

## Technologies Used
- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- SQL and SQLite
- Jupyter Notebook
- Power BI

## Dataset Overview
The dataset contains:
- 3,395 charging sessions
- 85 unique drivers
- 105 charging stations
- 25 charging sites

The historical dataset covers November 18, 2014, to October 4, 2015.

## Project Workflow
1. Data Loading and Understanding
2. Data Cleaning and Preprocessing
3. Exploratory Data Analysis (EDA)
4. SQL Database Integration using SQLite
5. Charging Demand Prediction using Random Forest
6. Anomaly Detection
7. Power BI Dashboard Development

## Key Insights
- Total Charging Sessions: 3,395
- Total Energy Consumption: 19,723.69 kWh
- Total Revenue: $401.52
- Detected Anomalies: 68
- Anomaly Rate: 2.00%

## Machine Learning
A Random Forest model was implemented for charging demand prediction.

Model Evaluation:
- MAE: 0.5733
- RMSE: 1.1681
- R² Score: 0.6236

The project also includes a 24-hour future charging demand prediction.

## Anomaly Detection
Anomaly detection was performed to identify unusual charging sessions.

- Normal Sessions: 3,327
- Anomalous Sessions: 68
- Anomaly Rate: 2.00%

## Power BI Dashboard
The interactive dashboard contains two pages:

**Page 1 – Charging Analytics**
- Total Sessions
- Total Energy
- Total Revenue
- Sessions by Platform
- Top Charging Stations
- Revenue by Location
- Hourly Demand Analysis
- Weekday Analysis

**Page 2 – Predictive Analytics**
- Predicted Sessions
- Total Anomalies
- Anomaly Rate
- Future Demand Prediction
- Normal vs Anomalous Sessions
- Anomaly Analysis

## Project Files
- `station_data_dataverse.csv` – Original dataset
- `EV_Charging_Cleaned_Data.csv` – Cleaned dataset
- `EV_Charging_Analytics.ipynb` – Main analysis and machine learning notebook
- `EV_Charging_Analytics.db` – SQLite database
- `EV_Charging_Anomaly_Results.csv` – Anomaly detection results
- `EV_Charging_Demand_Predictions.csv` – Future demand predictions
- `EV_Charging_Analytics_Dashboard.pbix` – Power BI dashboard

## How to Run
1. Clone or download this repository.
2. Install the required Python libraries.
3. Open `EV_Charging_Analytics.ipynb` in Jupyter Notebook.
4. Run the notebook cells in sequence.
5. Open `EV_Charging_Analytics_Dashboard.pbix` in Power BI Desktop to explore the dashboard.

## Conclusion
This project demonstrates how data analytics and machine learning can be used to understand EV charging behavior, analyze energy consumption, detect anomalies, and forecast charging demand. It combines data processing, SQL, predictive analytics, and business intelligence into one practical project.