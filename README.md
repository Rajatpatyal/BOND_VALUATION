# Treasury Market Liquidity & Sentiment Analytics Platform

## Overview

Treasury Market Liquidity & Sentiment Analytics Platform is a Python-based fixed-income analytics solution that leverages FINRA Treasury Daily Aggregates data to analyze U.S. Treasury market activity, liquidity trends, dealer participation, and market sentiment.

The project demonstrates real-world financial analytics using live FINRA production APIs and generates professional PDF reports suitable for portfolio management, treasury analysis, market surveillance, and investment research.

---

## Features

### Data Acquisition

* OAuth2 authentication with FINRA API
* Automated retrieval of Treasury Daily Aggregate data
* Pagination support for large datasets
* CSV export of raw and processed data

### Liquidity Analytics

* Treasury market liquidity scoring
* Dealer vs Interdealer participation analysis
* Trading activity by maturity bucket
* Product category liquidity analysis

### Market Sentiment

* 30-Day Rolling Liquidity Average
* Treasury Market Sentiment Score
* Liquidity trend analysis
* Market participation monitoring

### Reporting

* Automated PDF report generation
* Executive summary dashboard
* Treasury liquidity visualizations
* Sentiment trend charts
* Maturity bucket analysis charts

---

## Dataset

### FINRA Treasury Daily Aggregates

The dataset contains aggregated Treasury trading information including:

| Field                      | Description                       |
| -------------------------- | --------------------------------- |
| tradeDate                  | Trading date                      |
| yearsToMaturity            | Treasury maturity bucket          |
| dealerCustomerVolume       | Dealer-to-customer trading volume |
| dealerCustomerCount        | Dealer-to-customer trade count    |
| atsInterdealerVolume       | Interdealer volume                |
| atsInterdealerCount        | Interdealer trade count           |
| volumeWeightedAveragePrice | Average trade price               |
| benchmark                  | Treasury benchmark classification |
| productCategory            | Treasury product category         |

---

## Architecture

```text
FINRA API
    ↓
Python ETL
    ↓
Pandas Data Processing
    ↓
Liquidity & Sentiment Engine
    ↓
Analytics Layer
    ↓
Charts & Visualizations
    ↓
PDF Report Generation
```

---

## Analytics Produced

### Liquidity Score

Liquidity Score is calculated as:

Liquidity Score =
Dealer Customer Volume +
ATS Interdealer Volume

### Dealer Participation

Dealer Participation % =
Dealer Customer Volume /
(Dealer Customer Volume + ATS Volume)

### Market Sentiment Score

Sentiment Score =
Current Liquidity /
30-Day Average Liquidity

Interpretation:

* > 1.20 = High Market Activity
* 1.00 = Normal Activity
* < 0.80 = Reduced Market Activity

---

## Installation

Install required dependencies:

```bash
pip install requests pandas matplotlib reportlab
```

---

## Configuration

Update the following variables:

```python
CLIENT_ID = "YOUR_CLIENT_ID"
CLIENT_SECRET = "YOUR_CLIENT_SECRET"
```

For production deployments, use environment variables instead of hardcoded credentials.

```python
import os

CLIENT_ID = os.getenv("FINRA_CLIENT_ID")
CLIENT_SECRET = os.getenv("FINRA_CLIENT_SECRET")
```

---

## Running the Project

```bash
python Bond_Valuation_Prod.py
```

---

## Generated Outputs

### CSV Files

* treasuryDailyAggregates_FULL.csv
* daily_liquidity.csv
* daily_sentiment.csv
* maturity_analysis.csv
* benchmark_analysis.csv
* product_analysis.csv
* dashboard_summary.csv

### Charts

* treasury_liquidity.png
* treasury_sentiment.png
* maturity_liquidity.png
* product_liquidity.png

### PDF Report

* Treasury_Market_Analytics_Report.pdf

---

## Example Business Use Cases

### Portfolio Management

* Monitor Treasury market liquidity
* Analyze dealer participation
* Track maturity bucket activity

### Treasury Trading Desk

* Identify liquidity shifts
* Monitor market participation
* Evaluate market sentiment

### Risk Management

* Assess liquidity conditions
* Monitor market stress indicators
* Track volume concentration

### Market Surveillance

* Detect unusual trading activity
* Monitor benchmark movements
* Analyze participation trends

---

## Future Enhancements

* Yield Curve Construction
* Duration Analytics
* Convexity Analysis
* Treasury Auction Analysis
* VaR Calculations
* Interest Rate Forecasting
* Power BI Dashboard Integration
* Databricks Delta Lake Integration
* Machine Learning Liquidity Forecasting

---

## Technology Stack

* Python
* FINRA Fixed Income API
* Pandas
* Matplotlib
* ReportLab
* REST APIs

---

## Disclaimer

This project is intended for educational, research, and portfolio demonstration purposes. It does not constitute investment advice or trading recommendations.

---

## Author

Rajat Patyal

MissionVision

https://missionvision.biz

