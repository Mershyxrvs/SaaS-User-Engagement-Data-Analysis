# SaaS User Engagement Data Analysis 📊

Analyzing user engagement patterns across subscription tiers for a **SaaS platform** using exploratory data analysis (EDA).

## Overview

This project explores a synthetic SaaS user dataset to uncover engagement trends, revenue distribution, churn risks, and feature adoption across different subscription plans (Basic, Pro, Enterprise) and regions.

## Dataset

120 SaaS users across 5 countries with the following attributes:

| Column | Description |
|--------|-------------|
| UserID | Unique user identifier |
| SignupDate | Account creation date |
| Country | User location (USA, Canada, UK, Germany, Brazil) |
| SubscriptionPlan | Basic / Pro / Enterprise |
| MonthlyRevenue | Revenue generated per user ($) |
| AvgWeeklyLogins | Average logins per week |
| SupportTickets | Number of support tickets raised |
| LastActivityDaysAgo | Days since last activity |
| FeatureUsageScore | Feature adoption score (0–100) |

## Key Insights

- **Revenue distribution** across subscription tiers
- **Churn risk** analysis (users with >60 days inactivity)
- **Feature adoption** vs login frequency correlation
- **Country-wise** revenue contribution
- **Support ticket** patterns by plan type

## Tech Stack

- Python 3
- Pandas, NumPy — data analysis
- Matplotlib, Seaborn — visualization
- Jupyter Notebook

## Quick Start

```bash
pip install -r requirements.txt
jupyter notebook saas_user_engagement_analysis.ipynb
```
