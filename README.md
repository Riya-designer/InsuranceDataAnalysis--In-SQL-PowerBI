# Prism Insurance Pvt. Ltd. – Power BI Dashboard Project

## Overview

The **Prism Insurance Dashboard** is a Power BI Business Intelligence project developed to analyze insurance policy performance, customer demographics, claims distribution, premium collection, and operational KPIs.

This project demonstrates how data visualization and analytics can help insurance companies improve decision-making, monitor claims efficiently, and track policy performance in real time.

---

# Business Problem

Insurance companies often manage massive amounts of customer, policy, and claim data.
Traditional reporting systems are time-consuming and difficult to analyze.

The company required a centralized dashboard solution to:

* Monitor premium collection
* Track claim performance
* Analyze customer demographics
* Identify active and inactive policies
* Improve operational efficiency
* Generate business insights faster

---

# Objectives

The main objectives of this project were:

* Create an interactive Power BI dashboard
* Track claim and premium KPIs
* Analyze policy performance by type
* Monitor customer segmentation
* Improve business reporting using visual analytics
* Provide actionable insights for management teams

---

# Tools & Technologies Used

| Tool           | Purpose                        |
| -------------- | ------------------------------ |
| Power BI       | Dashboard Development          |
| Power Query    | Data Cleaning & Transformation |
| DAX            | KPI Calculations & Measures    |
| Excel / CSV    | Dataset Source                 |
| Data Analytics | Business Insights              |

---

# Dashboard Features

## KPI Cards

* Premium Amount
* Coverage Amount
* Claim Amount

## Interactive Filters

* Policy Number
* Claim Number
* Customer ID

## Visualizations

* Premium Amount by Policy Type
* Claim Amount by Age Group
* Active vs Inactive Policies
* Claim Status Analysis
* Gender-based Customer Distribution
* Claim Settlement Matrix

---

# Key Insights

## Premium Analysis

* Travel insurance generated the highest premium amount.
* Health and Auto policies showed strong customer engagement.

## Claims Analysis

* Adults contributed the highest claim amount.
* Rejected claims indicate operational improvement opportunities.

## Customer Segmentation

* Active policies outnumber inactive policies.
* Gender-based segmentation helps understand customer behavior.

---

# User Persona

## Persona: Rahul Mehta

| Attribute   | Details                                              |
| ----------- | ---------------------------------------------------- |
| Age         | 38 Years                                             |
| Role        | Insurance Operations Manager                         |
| Goals       | Faster reporting, claim tracking, customer retention |
| Pain Points | Manual reporting, scattered data, delayed insights   |

### User Needs

* Real-time KPI tracking
* Simplified claim analysis
* Customer segmentation visibility
* Interactive dashboard filtering

---

# User Research

Research was conducted by analyzing common insurance industry challenges and reporting workflows.

## Findings

* Insurance managers prefer visual dashboards over spreadsheets.
* Real-time claim monitoring improves decision-making.
* Customer segmentation improves retention strategy.
* Claim settlement tracking is a critical KPI.
* Interactive filtering improves user experience.

## User Expectations

* Easy-to-read dashboard
* Faster business insights
* Real-time operational monitoring
* Better customer analysis

---

# Competitive Analysis

## Competitors Studied

* PolicyBazaar Analytics
* ICICI Lombard Reporting Systems
* HDFC ERGO Dashboards
* Bajaj Allianz Analytics Interfaces

## Competitive Insights

| Competitor Feature     | Observation          |
| ---------------------- | -------------------- |
| Financial KPI Tracking | Common Feature       |
| Customer Segmentation  | Limited Availability |
| Interactive Filtering  | Highly Effective     |
| Dark Theme Dashboards  | Improved Readability |

## Unique Value Proposition

This dashboard combines:

* Business KPIs
* Customer Analytics
* Claim Analysis
* Interactive Storytelling
* Modern Dashboard UI

---

# Data Cleaning & Transformation

The dataset was cleaned and transformed using Power Query.

## Steps Performed

* Removed null values
* Corrected data types
* Created calculated columns
* Built DAX measures
* Structured data relationships

---

# DAX Measures Used

Examples of DAX calculations:

```DAX
Total Premium Amount = SUM(Insurance[PremiumAmount])

Total Claim Amount = SUM(Insurance[ClaimAmount])

Active Policies = CALCULATE(COUNT(Insurance[PolicyNumber]), Insurance[Status] = "Active")
```

---

# Project Workflow

1. Data Collection
2. Data Cleaning
3. Data Transformation
4. Data Modeling
5. KPI Creation using DAX
6. Dashboard Design
7. Insight Generation
8. Business Storytelling

---

# Business Impact

This dashboard helps insurance companies:

* Improve operational efficiency
* Track claims faster
* Monitor policy performance
* Identify inactive customers
* Generate business reports instantly
* Make data-driven decisions

---

# Skills Demonstrated

## Data Analytics Skills

* Data Cleaning
* Data Transformation
* Data Visualization
* KPI Reporting
* Business Analysis
* Dashboard Storytelling

## Technical Skills

* Power BI
* DAX
* Power Query
* Excel Analytics

---

# How to Use

1. Download the Power BI (.pbix) file.
2. Open the file in Power BI Desktop.
3. Refresh the dataset.
4. Explore the dashboard using filters and visuals.

---

# Future Improvements

* Add predictive analytics
* Include AI-based claim forecasting
* Build mobile responsive dashboards
* Add customer retention prediction models

---

# LinkedIn Project Description

🚀 Excited to share my latest Power BI project – **Prism Insurance Dashboard**!

In this project, I analyzed insurance claims, customer demographics, premium trends, and policy performance using Power BI.

### Key Highlights

* Interactive dashboard design
* KPI-based reporting
* Customer segmentation analysis
* Claims performance tracking
* Business storytelling through visualization

### Tools Used

Power BI | DAX | Power Query | Excel | Data Analytics

#PowerBI #DataAnalytics #InsuranceAnalytics #BusinessIntelligence #DashboardDesign #DataVisualization #GitHubProjects

---

# Conclusion

The Prism Insurance Dashboard project demonstrates the power of Business Intelligence in the insurance industry.

This project showcases:

* Analytical thinking
* Data storytelling
* Dashboard design skills
* KPI reporting
* User-focused analytics

The dashboard provides valuable insights that help businesses make smarter and faster decisions.

---

# Author

**Riya Sharma**

UI/UX Designer | Aspiring Data Analyst | Power BI Enthusiast
