# Contact Centre Demand Forecasting

## Project Overview

An end-to-end data science project focused on analysing contact centre operations and forecasting incoming call volumes using statistical and machine learning techniques.

The project explores historical demand patterns, evaluates service performance, develops forecasting models and compares their predictive accuracy to identify a suitable approach for demand forecasting.

## Problem Statement

Contact centres experience fluctuations in incoming call volumes, which can affect service performance and operational planning.

This project investigates how historical contact centre data can be used to identify demand patterns, analyse service performance and forecast future incoming call volumes to support data-driven operational planning.

## Objectives

- Analyse historical incoming call patterns and identify temporal trends.
- Examine weekly seasonality and unusual demand fluctuations.
- Evaluate service performance using call abandonment, answer speed and waiting time.
- Develop and compare statistical and machine learning forecasting models.
- Evaluate model performance using appropriate error metrics.
- Identify the most effective forecasting approach among the evaluated models.

## Dataset

The project uses the **Call Center Data v2** dataset, shared by the UCSD–Intuit Data Science Initiative.

- **Observations:** 1,247 daily records
- **Time period:** January 2022 – May 2025
- **Granularity:** Daily

**Key attributes:**

| Attribute | Description |
|---|---|
| Date | Observation date |
| Incoming Calls | Total incoming calls |
| Answered Calls | Calls answered by the contact centre |
| Abandoned Calls | Calls abandoned before being answered |
| Answer Speed (AVG) | Average time taken to answer calls |
| Talk Duration (AVG) | Average call talk duration |
| Waiting Time (AVG) | Average customer waiting time |

The dataset was examined for missing values, duplicate records, date continuity and consistency between incoming, answered and abandoned calls.

## Technologies Used

- **Programming:** Python
- **Data Manipulation:** Pandas, NumPy
- **Visualization:** Matplotlib, Seaborn
- **Machine Learning:** Scikit-learn
- **Statistical Modelling:** Statsmodels
- **Environment:** Jupyter Notebook, VS Code

## Project Workflow

1. **Data Understanding and Preprocessing:** Examined dataset structure, data types, date continuity and data consistency.

2. **Exploratory Data Analysis:** Analysed descriptive statistics, demand trends, weekly and monthly patterns, service indicators and unusual demand periods.

3. **Time-Series Decomposition:** Separated incoming call volume into trend, seasonal and residual components using weekly seasonal decomposition.

4. **Feature Engineering:** Created calendar-based features, lag variables and rolling averages to capture temporal demand patterns.

5. **Train-Test Split:** Used chronological splitting, allocating 80% of observations for training and 20% for testing.

6. **Forecasting:** Developed baseline, statistical and machine learning forecasting models.

7. **Model Evaluation:** Compared predictions using MAE, RMSE and WAPE. Conducted feature importance and residual analysis.

## Exploratory Data Analysis

The exploratory analysis focused on:

- Daily, monthly and yearly incoming call trends.
- Weekly demand seasonality.
- Variations in answered and abandoned calls.
- Abandonment rates and service performance indicators.
- Unusual demand spikes and fluctuations.
- Relationships between incoming call volume and service performance.

The analysis identified a significant demand surge during April–June 2024 and consistently lower incoming call volumes on Sundays.

## Feature Engineering

The following features were developed using historical incoming call volumes:

| Feature | Description |
|---|---|
| Day_of_Week | Day of the week |
| Month | Calendar month |
| Is_Weekend | Weekend indicator |
| Lag_1 | Previous day's incoming calls |
| Lag_7 | Incoming calls from the previous week |
| Rolling_Mean_7 | Previous seven days' average call volume |
| Rolling_Mean_30 | Previous thirty days' average call volume |

Lag and rolling features were constructed using historical observations to prevent future information leakage.

## Forecasting Models

Four forecasting approaches were implemented and evaluated:

1. **Naive Forecast:** Uses the previous day's incoming call volume as the next day's prediction.
2. **Seasonal Naive Forecast:** Uses the corresponding weekday's call volume from the previous week.
3. **Holt-Winters Exponential Smoothing:** Models trend and weekly seasonality using an additive formulation.
4. **Random Forest Regressor:** Uses engineered temporal and historical features to capture nonlinear relationships in call demand.

An expanding-window, rolling one-day-ahead evaluation approach was used to simulate sequential forecasting as actual observations became available.

## Model Evaluation

The models were evaluated using:

- **MAE (Mean Absolute Error):** Measures average absolute prediction error.
- **RMSE (Root Mean Squared Error):** Penalizes larger prediction errors.
- **WAPE (Weighted Absolute Percentage Error):** Measures aggregate absolute prediction error relative to total actual call volume.

### Model Performance

| Model | MAE | RMSE | WAPE |
|---|---:|---:|---:|
| Naive Forecast | 101.04 | 141.17 | 48.82% |
| Seasonal Naive | 81.32 | 126.59 | 39.30% |
| Holt-Winters | 62.94 | 91.50 | 30.41% |
| Random Forest | **56.79** | **87.97** | **27.44%** |

Random Forest achieved the lowest error across all three evaluation metrics and was selected as the best-performing model among the approaches evaluated.

## Key Findings

- Incoming call demand exhibited noticeable weekly seasonality, with Sundays consistently recording lower volumes.
- A significant demand surge was observed during April–June 2024.
- Seasonal Naive forecasting outperformed standard Naive forecasting, indicating the predictive value of weekly patterns.
- Random Forest achieved a WAPE of 27.44%, outperforming the other evaluated models.
- Previous-day call volume, seven-day rolling average and day of the week were the most influential features in the training-fitted Random Forest model.
- Residual analysis showed that sudden and unusual demand fluctuations remained difficult to predict.

## Limitations

- The dataset contains daily observations and does not provide intraday call arrival patterns.
- Agent availability, staffing levels and shift schedules are not available.
- External factors influencing call demand are not included.
- Unexpected demand spikes remain challenging for the forecasting models.
- Model performance was evaluated on a single chronological test period and may vary across other periods.

## Future Scope

- Explore additional forecasting techniques and model tuning.
- Investigate external variables that may influence call demand.
- Extend the analysis to intraday demand forecasting when suitable data is available.
- Develop an interactive dashboard for demand monitoring and forecast visualization.
- Explore workforce planning and staffing optimization using additional operational data.

## How to Run the Project

**1. Clone the repository**

```bash
git clone https://github.com/premlamishra/Contact-Centre-Demand-Forecasting-.git
```

**2. Navigate to the project directory**

```bash
cd Contact-Centre-Demand-Forecasting-
```

**3. Create a virtual environment**

```bash
python -m venv venv
```

**4. Activate the virtual environment**

Windows PowerShell:

```powershell
.\venv\Scripts\Activate.ps1
```

**5. Install dependencies**

```bash
pip install -r requirements.txt
```

**6. Launch Jupyter Notebook**

```bash
jupyter notebook
```

Open the notebooks in the `notebooks` directory and execute the cells sequentially.

---
