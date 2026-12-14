# Advertising Analytics Dashboard

## Project Overview

This project presents an interactive BI dashboard for analyzing the effectiveness of advertising campaigns for a mobile application.

The dashboard helps monitor the full marketing funnel—from advertising costs to revenue and evaluates campaign performance across channels, campaign types, devices, and time periods.

---

## Business Task

Develop an interactive dashboard for business users that allows them to:

- monitor advertising campaign performance;
- evaluate marketing efficiency;
- compare acquisition channels;
- analyze campaign types;
- monitor ROI and conversion;
- support marketing budget planning.

---

## Target Users

- Marketing Managers
- Business Managers
- Executives

---

## Technologies

- SQL
- Apache Superset

---

## Data Sources

The dashboard is based on three datasets:

- Advertising costs
- User sessions
- Orders

The datasets are linked through user identifiers, allowing the entire customer journey to be analyzed—from the first session to the completed purchase.

---

## Dashboard Structure

The dashboard consists of four analytical pages:

1. Key Metrics
2. Campaign Types
3. Advertising Channels
4. Device Types

Interactive filters allow users to analyze the data by:

- Date
- Campaign Type
- Advertising Channel
- Device Type
- Time Granularity

---

## Dashboard Preview

### Dashboard Overview

![Dashboard Overview](images/dashboard_overview.png)

---

### Key Metrics

![Key Metrics](images/01_key_metrics.jpg)

---

### Campaign Types

![Campaign Types](images/02_campaign_types.jpg)

---

### Advertising Channels

![Advertising Channels](images/03_advertising_channels.jpg)

---

### Device Types

![Device Types](images/04_device_types.jpg)

---

## Key Metrics

The dashboard includes the following business metrics:

- Revenue
- Advertising Cost
- ROI
- Orders
- Conversion Rate
- Average Session Duration

---

## Key Insights

The dashboard enables users to:

- identify the most effective advertising channels;
- compare campaign performance;
- analyze user behavior across device types;
- monitor marketing ROI;
- support advertising budget optimization.

---

## Analytical Findings

*Period: May 2019 – April 2020.*

### Paid advertising was unprofitable for most of the year

- Return on ad spend for all three campaign types (CPC, content, mail) **stayed negative from May 2019 to March 2020**, mostly between −30% and −70%.
- The ad balance (revenue minus costs) was negative every month, with the largest loss in December 2019 (−21k).
- **April 2020 was the turning point:** mail campaigns reached ROI of about **+53%**, and CPC and content campaigns came close to break-even.

### Channel performance differs sharply

- **Organic traffic** is the largest source of users in every month.
- Although campaign types were unprofitable on average, several individual paid channels reached **ROI of 150–300%** by early 2020, while others stayed deeply negative all year. Budget should be moved from the weakest channels to the strongest.
- Average session length is about **30 minutes for every channel**, so channels differ in conversion and cost, not in engagement.

### Audience and devices

- **330k users in total:** iPhone 36%, Android 23%, Mac 20%, PC 20%.
- Monthly active users grew from ~20k to ~33k, with iPhone users growing fastest.

### Recommendations

1. Cut or reduce spend on channels that stayed unprofitable all year.
2. Scale the channels with ROI above 100% and keep monitoring them monthly.
3. Treat iPhone users as the core audience when planning campaigns and creatives.

---

## SQL

The SQL query used to prepare the analytical dataset is available in [`sql/dataset_preparation.sql`](sql/dataset_preparation.sql).
