# Supply Chain Value Leakage Audit

## Project Overview
This project bridges the gap between *Logistics Operations* and *Financial Risk*. Working in supply chain support, I identified that shipment delays are often treated as technical issues rather than financial ones. I built this end-to-end pipeline to quantify exactly how much money is "leaking" from the business due to these delays.

### Data Source
The data used in this audit is the *DataCo Smart Supply Chain Dataset* from  https://www.kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis). It contains 180k+ records of transactional and shipping data.

## Tech Stack
* *SQL:* Data Aggregation and Categorical Grouping.
* *Python:* Data Cleaning, OLS Regression (Statsmodels), T-Testing.
* *Power BI:* Executive Dashboarding & Root-Cause Analysis.

## Key Insights
* *The Price of Time:* Every 1-day delay costs *$2.48* in value leakage.
* *Product Risk:* Computers are the most volatile category, with a *$76.92* risk penalty per late shipment.
* *The Volume vs. Intensity Paradox:* While *Debit* transactions have the highest total loss (Volume), *Cash* payments have the highest average leakage (Intensity).

## 📈 Dashboard Preview
![Supply Chain Dashboard](Dashboard.png)

---
Note: This project was a proactive initiative to demonstrate how technical EDI and logistics data can be used for financial auditing and profit recovery.

## 👤 Author

**Sojarna Dutta**
MA Applied Economics | Associate Analyst
[LinkedIn](https://www.linkedin.com/in/sojarna-dutta) · [GitHub](https://github.com/soj-coding)
