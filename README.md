# Project# Global Olympic Medal & Athlete Analytics Dashboard

An end-to-end Excel, Power Query, and Power BI project analyzing historical Olympic Games data (1896–2016) across **270K athlete participations**, **40K medals**, and **221 teams** to uncover country dominance, sport-level medal distributions, gender participation trends, and athlete demographics[span_8](start_span)[span_8](end_span)[span_9](start_span)[span_9](end_span)[span_10](start_span)[span_10](end_span)[span_11](start_span)[span_11](end_span)[span_12](start_span)[span_12](end_span).

---

## Project Overview

This project transforms historical Olympic athlete and event records into an interactive 4-page business intelligence report[span_13](start_span)[span_13](end_span)[span_14](start_span)[span_14](end_span)[span_15](start_span)[span_15](end_span). It enables users to explore medal trends across Summer and Winter Games, compare national performance, and analyze athlete physical metrics by sport and gender[span_16](start_span)[span_16](end_span)[span_17](start_span)[span_17](end_span)[span_18](start_span)[span_18](end_span).

### Analytics Workflow
* **Data Cleaning & Preparation:** Standardized missing values, handled medal vs. non-medal records, and formatted athlete demographics and event attributes in Excel and Power Query[span_19](start_span)[span_19](end_span)[span_20](start_span)[span_20](end_span).
* **Data Modeling:** Structured fact and dimension tables using a Star Schema with One-to-Many relationships for fast cross-filtering[span_21](start_span)[span_21](end_span)[span_22](start_span)[span_22](end_span).
* **DAX Development:** Created custom DAX measures for Total Medals, Gold/Silver/Bronze counts, Total Participations, Medal Win Rate %, and average athlete demographics[span_23](start_span)[span_23](end_span)[span_24](start_span)[span_24](end_span)[span_25](start_span)[span_25](end_span)[span_26](start_span)[span_26](end_span).
* **Dashboard Development:** Designed a 4-page interactive Power BI report with dynamic slicers, cross-filtering, and navigation buttons[span_27](start_span)[span_27](end_span)[span_28](start_span)[span_28](end_span)[span_29](start_span)[span_29](end_span)[span_30](start_span)[span_30](end_span)[span_31](start_span)[span_31](end_span).

---

## Key Findings

* **Overall Scale:** Analyzed **270K total athlete participations** resulting in **40K total medals** (~13K Gold, ~13K Silver, and ~13K Bronze)[span_32](start_span)[span_32](end_span).
* **Top Performing Nations:** The **United States**, **Soviet Union**, **Germany**, **Great Britain**, and **France** lead overall historical medal counts[span_33](start_span)[span_33](end_span), while **Canada**, the **United States**, **Norway**, **Sweden**, and **Finland** dominate the Winter Olympics (5,695 total Winter medals across 119 NOCs)[span_34](start_span)[span_34](end_span).
* **Top Medal-Producing Sports:** **Athletics** (38,624 records / 3,969 medals), **Gymnastics** (2,256 medals), and **Swimming** (3,048 medals) account for the highest volume of podium finishes[span_35](start_span)[span_35](end_span)[span_36](start_span)[span_36](end_span).
* **Athlete Profile & Participation Trends:** Across **102K unique athletes**, the average competitor is **26.06 years old**, **177.83 cm** tall, and weighs **74.12 kg**[span_37](start_span)[span_37](end_span), with total participation and female representation rising sharply throughout the 20th century[span_38](start_span)[span_38](end_span)[span_39](start_span)[span_39](end_span).

---

## Dashboard Pages

### 1. Olympic Medal Performance Overview
Provides an executive summary of historical Olympic performance across all Games[span_40](start_span)[span_40](end_span)[span_41](start_span)[span_41](end_span).
* **KPI Cards:** Total Medals (40K), Gold Medals (13K), Silver Medals (13K), Bronze Medals (13K), Total Participations (270K)[span_42](start_span)[span_42](end_span).
* **Visuals:** Total Medals by Team (Treemap), Top 10 Sports by Medal Count (Column Chart), Medal Win Rate % by Age Group (Donut Chart), Male vs. Female Athletes by Sport, Medal Trend by Games, and detailed Athlete/Sport Medal Matrices[span_43](start_span)[span_43](end_span).
* **Slicers:** Sport, City, Games, Gender (F/M), and Year[span_44](start_span)[span_44](end_span).

### 2. Athlete Analysis
Focused on competitor demographics, physical attributes, and sport-level breakdowns[span_45](start_span)[span_45](end_span).
* **KPI Cards:** Total Athletes (102K), Average Age (26.06), Average Height (177.83 cm), Average Weight (74.12 kg), Total Medals (29K)[span_46](start_span)[span_46](end_span).
* **Visuals:** Athlete Demographics Scatter Plot (Average Height vs. Average Weight), Medal Breakdown by Sport Matrix, Sports & Event Bar Chart, and Gender Participation Over Time Area Chart[span_47](start_span)[span_47](end_span).
* **Slicers:** Season (Summer/Winter), Gender (F/M), Sport, Event, and Year Range[span_48](start_span)[span_48](end_span).

### 3. Country & Games Medal Analysis
Focused on geographic performance and seasonal comparisons across National Olympic Committees (NOCs)[span_49](start_span)[span_49](end_span).
* **KPI Cards:** Count of NOC (119), Count of Event (119), Count of Team (221), Total Medals (5,695), Medal Win Rate % (0.12)[span_50](start_span)[span_50](end_span).
* **Visuals:** Top Countries by Sports & Events, Athlete Medal Breakdown Table by Games, Gender Participation Over Time, Medal Trend Over Olympic Years by Top Countries, and Medal Mix by Top Countries[span_51](start_span)[span_51](end_span).
* **Slicers:** Season (Summer/Winter), NOC, Sport, and Games[span_52](start_span)[span_52](end_span).

### 4. Count of Medal by NOC
Dedicated breakdown comparing medal share and percentage contribution across National Olympic Committees[span_53](start_span)[span_53](end_span).

---

## Power BI Features Implemented

* Dynamic Slicers (Season, Year, Sport, Event, NOC, City, Games, Gender)[span_54](start_span)[span_54](end_span)[span_55](start_span)[span_55](end_span)[span_56](start_span)[span_56](end_span)[span_57](start_span)[span_57](end_span)
* Interactive Cross-Filtering & Visual Highlighting[span_58](start_span)[span_58](end_span)
* Custom Page Navigation Buttons[span_59](start_span)[span_59](end_span)[span_60](start_span)[span_60](end_span)[span_61](start_span)[span_61](end_span)[span_62](start_span)[span_62](end_span)
* Custom DAX Measures & Calculated Metrics[span_63](start_span)[span_63](end_span)[span_64](start_span)[span_64](end_span)
* Star Schema Data Modeling[span_65](start_span)[span_65](end_span)[span_66](start_span)[span_66](end_span)

---

## Repository Files

| File | Description |
| :--- | :--- |
| `Global_Olympic_Analystics_Report.pbix` | Interactive 4-page Power BI Desktop report file |
| `Dashboard_Preview.pdf` | PDF export of all dashboard pages for quick viewing |
| `README.md` | Project documentation, methodology, and key insights |

---

## Tools & Technologies Used

* **Microsoft Excel** (Initial data exploration and validation)[span_67](start_span)[span_67](end_span)[span_68](start_span)[span_68](end_span)
* **Power Query** (Data cleaning, transformation, and standardization)[span_69](start_span)[span_69](end_span)[span_70](start_span)[span_70](end_span)
* **Power BI Desktop** (Data modeling, visual design, and interactivity)[span_71](start_span)[span_71](end_span)[span_72](start_span)[span_72](end_span)
* **DAX** (Calculated measures and KPIs)[span_73](start_span)[span_73](end_span)[span_74](start_span)[span_74](end_span)
* **GitHub** (Version control and portfolio documentation)[span_75](start_span)[span_75](end_span)
