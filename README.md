
# Macroeconomic Forecasting Using MATLAB

## Project Overview

This project implements a macroeconomic nowcasting and forecasting framework using MATLAB and Dynamic Factor Models (DFM).

The framework analyses multiple economic indicators collected at different frequencies to estimate current economic conditions and forecast key macroeconomic variables, particularly Real GDP Growth.

Based on the research framework developed by the Federal Reserve Bank of New York (FRBNY), this project demonstrates the application of econometric techniques, statistical modelling, and time-series analysis in macroeconomic research.

## Research Objectives

- Analyse multiple macroeconomic indicators to understand economic conditions.
- Estimate latent economic factors using Dynamic Factor Models.
- Generate nowcasts and forecasts of Real GDP Growth.
- Incorporate monthly and quarterly economic observations.
- Examine the impact of newly available economic information on forecasts.

## Methodology

The project follows a Dynamic Factor Model (DFM) framework.

Key techniques include:

- Dynamic Factor Modelling (DFM)
- Kalman Filtering and Smoothing
- Expectation-Maximization (EM) Algorithm
- Time-Series Analysis
- Missing Data Estimation
- GDP Nowcasting and Forecasting

## Technologies Used

- **Programming Language:** MATLAB
- **Statistical Modelling:** Dynamic Factor Models
- **Econometric Methods:** Time-Series Analysis
- **Estimation Techniques:** Kalman Filter and EM Algorithm
- **Data Source:** Federal Reserve Economic Data (FRED)

## Repository Structure

```text
Macroeconomic-Forecasting/
│
├── data/
│   └── Example macroeconomic datasets
│
├── functions/
│   └── Model estimation and forecasting functions
│
├── example_DFM.m
├── example_Nowcast.m
├── ResDFM.mat
├── Spec_US_example.xls
├── LICENSE
└── README.md
```

## How It Works

1. Load and organize monthly and quarterly economic indicators.
2. Transform and standardize the input data.
3. Estimate common economic factors using a Dynamic Factor Model.
4. Apply Kalman filtering and smoothing to estimate latent factors.
5. Update model parameters using the EM algorithm.
6. Generate nowcasts and forecasts for the target economic variable.

## Economic Applications

This framework can support research in:

- Macroeconomic monitoring
- GDP growth estimation
- Economic forecasting
- Business cycle analysis
- Financial and economic research
- Real-time assessment of economic conditions

## Learning Outcomes

Through this project, I explored the application of econometric modelling and statistical estimation techniques to macroeconomic data.

The project strengthened my understanding of dynamic factor models, state-space representations, Kalman filtering, and real-time economic forecasting.

## Reference Research

Bok, B., Caratelli, D., Giannone, D., Sbordone, A. M., & Tambalotti, A.


