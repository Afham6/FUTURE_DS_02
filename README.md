# 📊 Social Media Campaign Performance Tracker Dashboard  

![Dashboard Preview](dashboard_screenshot.png.png)  
*Visual overview of the Power BI Dashboard showing key metrics and visuals.*

---

## 🧩 Project Overview  
This Power BI project analyzes and visualizes the performance of social media ad campaigns. It helps marketing teams and analysts gain insights into key performance metrics such as engagement, click-through rate (CTR), return on investment (ROI), and overall campaign effectiveness.  

The dashboard offers a clear, data-driven understanding of what worked, what didn’t, and where improvements can be made for future campaigns.  

---

## 🎯 Objectives  
- Evaluate how well the ad campaigns performed.  
- Identify which posts or ads achieved the **highest engagement**.  
- Measure **Click-Through Rate (CTR)** and **Return on Investment (ROI)**.  
- Provide insights and recommendations for improving future campaigns.  

---

## 🧹 Data Cleaning & Preparation  
Performed in **Power Query (Power BI)**:  
- Removed duplicates and irrelevant columns.  
- Standardized inconsistent campaign IDs and text values.  
- Converted data types for numeric and date fields.  
- Grouped and categorized missing or inconsistent values (e.g., labeled as “Unknown”).  

---

## 📈 Key Metrics & DAX Measures  

| Metric | Formula / Description |
|--------|-----------------------|
| **CTR (Click-Through Rate)** | `CTR = DIVIDE([Total Clicks], [Total Impressions], 0)` |
| **CPA (Cost Per Acquisition)** | `CPA = DIVIDE([Total Spend], [Total Conversions], 0)` |
| **ROI (Return on Investment)** | `ROI = DIVIDE([Total Revenue] - [Total Spend], [Total Spend], 0)` |
| **Engagement Rate** | `Engagement = DIVIDE([Total Engagements], [Total Impressions], 0)` |

---

## 📊 Dashboard Features  
- **Overview Page:** Summary of impressions, clicks, conversions, CTR, and ROI.  
- **Engagement Analysis:** Identifies top-performing ads/posts by engagement metrics.  
- **Campaign Comparison:** Allows filtering by date, platform, and campaign type.  
- **Recommendations:** Insights for optimizing future campaigns.  

---

## 🧠 Insights Gained  
- The top-performing ads had strong visuals and clear CTAs.  
- CTR averaged around *X%*, with notable spikes in *specific campaigns*.  
- ROI indicated *which ad channels* delivered the best returns.  
- Improvement areas: budget allocation and targeting optimization.  

---

## 🛠 Tools Used  
- **Power BI** – Data visualization and modeling  
- **Excel / CSV** – Data source  
- **Power Query** – Data cleaning and transformation  
- **DAX** – Calculated measures and KPIs  

---
## 👨‍💻 Author  
**H. Afham**  
Data Analyst | 
📧 *[https://www.linkedin.com/in/afham-h-8ba262284]*  
