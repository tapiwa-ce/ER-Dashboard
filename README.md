# Emergency Room Patient Experience Dashboard (Power BI)

This project analyzes patient experience and operational patterns in an Emergency Room (ER) using an interactive **Power BI dashboard**.

The dashboard explores key factors affecting ER performance including:

- Patient wait times
- Satisfaction scores
- Referral vs walk-in visits
- Patient demographics (age and race)
- Seasonal visit patterns
- Administrative vs non-administrative visits

The goal of this project is to identify trends and operational insights that can help healthcare administrators improve **patient satisfaction, service efficiency, and resource planning**.

---

# Project Objective

Emergency departments often struggle with unpredictable patient demand, long wait times, and varying patient satisfaction levels.

This dashboard was designed to answer the following questions:

- How do patient experience trends differ across **age groups and race**?
- How does **referral vs walk-in intake** affect patient outcomes?
- When do **patient volumes peak throughout the year**?
- What operational factors may be impacting **patient satisfaction and wait time**?

By visualizing these factors, the dashboard helps highlight operational inefficiencies and opportunities for improvement.

---

# Dashboard Overview

The main dashboard provides a high-level summary of ER operations including patient volume, satisfaction metrics, wait times, and demographic breakdowns.

It acts as a central hub for understanding overall ER performance and patient flow.

<p align="center">
<img src="media/dashboard.png" width="800">
</p>

Key metrics shown include:

- Total ER visits
- Average patient satisfaction
- Percentage of unrated services
- Average wait time
- Walk-in vs referred patient ratios
- Patient demographics and visit trends

---

# Referral vs Walk-In Analysis

One key question explored in this project is:

**How does referral vs walk-in intake affect patient experience?**

The dashboard compares outcomes between referred patients and walk-in patients.

<p align="center">
<img src="media/referrals.png" width="800">
</p>

Insights from this analysis show that referred patients tend to experience **better outcomes and smoother intake processes**, suggesting that structured referral systems may improve ER efficiency.

---

# Patient Experience Trends by Age and Race

Another core research question is:

**How do trends differ across age groups and racial demographics?**

Heatmap visualizations were used to identify patterns in patient experience metrics across demographic groups.

<p align="center">
<img src="media/trends.png" width="800">
</p>

These visualizations help highlight potential disparities in care experience across different patient populations.

---

## Heatmap Analysis

To explore how patient experience varies across demographic groups, a heatmap visualization was implemented in the dashboard. This visualization compares patient race against age groups and displays performance metrics such as wait time or satisfaction.

The image below shows part of the **DAX logic used to control the heatmap caption and dynamic behavior based on the selected metric**.

<p align="center">
<img src="media/hitmap.png" width="800">
</p>

This measure allows the heatmap to dynamically update its description depending on the selected parameter (for example switching between wait time and satisfaction analysis).

---

## Advanced Measures

Several custom **DAX measures** were created to identify important trends in the dataset.

The following example demonstrates how the dashboard identifies **minimum and maximum patient counts by month** so that peak and low activity periods can be highlighted in the visualizations.

<p align="center">
<img src="media/maxpoint.png" width="600">
</p>

These measures use variables and conditional logic to dynamically evaluate patient counts and highlight important points in time-series charts.

---

## Data Model and Relationships

To support time-based analysis, a dedicated **Date table** was created using DAX. This table generates a continuous calendar and extracts useful attributes such as:

- Year
- Month
- Weekday
- WeekType (weekday vs weekend)

This table is then linked to the main patient dataset to enable consistent filtering and time-based aggregation across the dashboard.

<p align="center">
<img src="media/relationship.png" width="600">
</p>

The relationship between the Date table and the patient dataset allows the dashboard to analyze ER visits across different time dimensions, enabling visuals such as monthly trends, weekday comparisons, and seasonal analysis.

---

# Key Findings

Several important insights were identified through the dashboard analysis.

### Seasonal Patient Volume

Patient visits fluctuate throughout the year, with:

- **Peak volume in August**
- **Lowest volume in February**

This suggests hospitals may need **dynamic staffing strategies** to handle seasonal demand.

---

### Wait Time Patterns

Average ER wait time is approximately **35 minutes**, but delays tend to increase during **morning hours**.

Adjusting staffing schedules during these periods could reduce delays.

---

### Patient Satisfaction

Patient satisfaction scores are relatively low and often **underreported**.

Some demographic groups report lower satisfaction levels, highlighting opportunities to improve equity in patient care.

---

### Referral System Benefits

Referred patients generally experience **better intake efficiency and outcomes** than walk-in patients.

Encouraging structured referrals may help reduce congestion in emergency departments.

---

# Tools and Technologies

This project was developed using:

- **Power BI Desktop**
- **DAX (Data Analysis Expressions)**
- **Power Query**
- **CSV dataset (Hospital ER dataset)**

The dashboard combines interactive visualizations, calculated measures, and relational data modeling to produce actionable insights.

---

# Future Improvements

This dashboard can be extended in several ways:

- Integrate **real-time hospital data feeds**
- Add **predictive analytics** to forecast patient demand
- Expand the model to include **multiple ER facilities**
- Implement automated patient satisfaction surveys

With these enhancements, the system could become a **decision-support tool for hospital administrators**.
