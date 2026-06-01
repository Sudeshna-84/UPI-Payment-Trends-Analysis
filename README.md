# India UPI Payment Trends Analysis & Forecasting (2019-2026)

## Problem Statement
India's UPI ecosystem has grown exponentially since 2016. This project analyzes 7 years of 
official NPCI transaction data to uncover growth patterns, seasonal trends, and network 
expansion — and forecasts the next 12 months of UPI transaction volume using machine learning.

## Dataset
- **Source:** National Payments Corporation of India (NPCI) — Official Website
- **Period:** April 2019 to March 2026
- **Size:** 84 months of data
- **Columns:** Month, Volume (In Mn.), Value (In Cr.), No. of Banks live on UPI

## Tools & Technologies
- **Python** — Pandas, Prophet (Facebook)
- **Power BI** — Interactive Dashboard
- **Data Source** — npci.org.in (Official Government Data)

## Key Insights
- UPI transaction volume grew **26x** from 2019 to 2025
- **December** is consistently the peak transaction month every year
- Number of banks on UPI grew from **144 in 2019 to 705 in 2026**
- Total transaction value crossed **₹29,97,473 Crores** in 2025
- Forecast predicts December 2026 reaching **25,894 Mn transactions**

## Project Structure
upi-payment-trends-analysis/
│
├── upi_payment_trends_analysis.ipynb  — Python code
├── UPI_Clean_Data.csv                 — Cleaned combined dataset
├── UPI_Forecast.csv                   — Prophet forecast output
├── UPI_Dashboard.pdf                  — Power BI Dashboard Export
└── README.md                          — Project documentation

## Forecasting
Used **Facebook Prophet** for time series forecasting:
- Trained on 84 months of historical data
- Forecasted next 12 months (April 2026 — March 2027)
- Model accounts for yearly seasonality and growth trends
- Predicted December 2026 volume: **25,894 Mn transactions**

## Business Applications
This analysis helps:
- **Banks** — Plan UPI infrastructure capacity
- **Fintech companies** — Understand market growth trajectory
- **Investors** — Assess digital payment market potential
- **NPCI/Government** — Track progress toward digital payment goals


