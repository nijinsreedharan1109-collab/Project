# Global Olympic Analytics Report

## Project Overview

This project focuses on analyzing historical Olympic Games data using **Microsoft Excel**, **Power Query**, and **Power BI Desktop**.

The objective was to transform raw Olympic athlete and event records into an interactive business intelligence solution capable of providing insights into overall medal performance, athlete demographics, gender participation trends, and country-level dominance across Summer and Winter Games.

The project follows an end-to-end data analytics workflow:
- Data Cleaning & Preprocessing
- Data Transformation in Power Query
- Data Modeling & Relationships
- DAX Measures & Calculated Columns
- Interactive Dashboard Development
- Key Insights Generation

---

## Project Objectives

The primary goals of this project were to:
- Clean and standardize raw Olympic athlete, event, and NOC datasets for analysis.
- Build a structured, scalable data model in Power BI.
- Create dynamic KPIs and DAX measures (Total Medals, Gold/Silver/Bronze counts, Total Participations, Medal Win Rate %, and Athlete Averages).
- Analyze medal distribution across top countries (NOCs), sports, and Olympic years.
- Track historical gender participation and demographic patterns (age, height, and weight).
- Deliver a multi-page interactive report with slicers, cross-filtering, and drill-through navigation.

---

## Tools and Technologies Used

- **Microsoft Excel** (Initial data inspection and cleaning)
- **Power Query** (Data transformation, handling missing values, and shaping tables)
- **Power BI Desktop** (Data modeling and interactive report design)
- **DAX (Data Analysis Expressions)** (Custom measures and KPIs)
- **GitHub** (Version control and portfolio documentation)

---

## Dashboard Pages

### 1. Olympic Medal Performance Overview
Provides a high-level executive summary of historical Olympic performance through core KPIs, team dominance, sport rankings, and age-group trends.

**Features**
- **KPI Cards:** Total Medals (`40K`), Gold Medals (`13K`), Silver Medals (`13K`), Bronze Medals (`13K`), and Total Participations (`270K`)
- **Male vs. Female Athletes by Sport:** Horizontal bar comparison across top sports
- **Total Medals by Team:** Treemap highlighting leading nations (United States, Soviet Union, Germany, Great Britain, France, Italy, Australia, Canada)
- **Athlete & Sport Medal Matrices:** Detailed breakdowns of Gold, Silver, Bronze, and No-Medal counts by athlete and sport
- **Medal Win Rate % by Age Group:** Donut chart analyzing medal distribution across age brackets
- **Top 10 Sports by Medal Count:** Ranked column chart led by Athletics, Swimming, Rowing, Gymnastics, and Fencing
- **Medals by Games:** Line trend tracking Gold, Silver, and Bronze medals across Olympic editions
- **Interactive Slicers:** Filter dynamically by Sport, City, Games, and Year

---

### 2. Athlete Analysis
Focused on athlete-level demographics, physical attributes, and long-term gender participation shifts.

**Features**
- **KPI Cards:** Total Athletes (`136K`), Average Age (`25.41`), Average Height (`175.26 cm`), Average Weight (`70.51 kg`), and Total Medals (`40K`)
- **Sports & Event Distribution:** Bar chart comparing participation across major sports
- **Athlete Demographics:** Scatter plot exploring relationships across physical metrics
- **Medal Breakdown by Sport:** Detailed matrix showing Bronze, Gold, Silver, No Medal, and Total counts per sport
- **Gender Participation Over Time:** Area/trend chart illustrating the growth of female and male participation across Olympic years
- **Interactive Slicers:** Season toggle (Summer / Winter), Gender (`F` / `M`), Sport, Event, and Year range slider

---

### 3. Country & Games Medal Analysis
Focused on National Olympic Committee (NOC) reach, event expansion, and historical medal trajectories by country.

**Features**
- **KPI Cards:** Count of NOC (`230`), Count of Event (`765`), Count of Team (`1,176`), Total Medals (`40K`), and Medal Win Rate % (`0.15`)
- **Sports & Event Breakdown:** Ranked bar chart by sport/country
- **Games & Athlete Medal Table:** Granular breakdown by Olympic Games edition and athlete
- **Gender Participation Over Time:** Historical column comparison by gender
- **Medal Trend Over Olympic Years by Top Countries:** Multi-line time-series comparing Team performance over time
- **Medal Mix by Top Countries:** Stacked horizontal bar chart comparing Gold, Silver, and Bronze shares across top nations
- **Interactive Slicers:** Season toggle (Summer / Winter), NOC, Sport, and Games

---

### 4. Count of Medal by NOC
Focused on comparing overall medal share across National Olympic Committees with drill-through navigation back to detailed views.

**Features**
- **Medal Share by NOC:** Visual breakdown of total medal counts and percentage shares across NOCs (USA, FRA, GBR, ITA, GER, CAN, JPN, SWE, AUS, HUN, and others)
- **Back Navigation Button:** Seamless page navigation for interactive report exploration

---

## Power BI Features Implemented

- Interactive Slicers & Season Toggles (Summer / Winter)
- Cross-Filtering & Cross-Highlighting across visuals
- Custom Navigation Buttons (Back buttons and page flow)
- Drill-Through & Cross-Report Filtering
- Custom DAX Measures & Aggregations
- Star Schema / Relational Data Modeling

---

## Data Model

A structured relational model was implemented in Power BI to optimize filter propagation and report performance:

- **Fact Table:** `[Olympic_Events / Athlete_Events]` *(contains athlete participations, physical attributes, event results, and medal outcomes)*
- **Dimension / Lookup Tables:** `[NOC_Regions / Country]`, `[Sports / Events]`, `[Games / Year]` *(update table names to match your exact Power BI Model view)*
- **Relationships:** Configured using One-to-Many (`1:*`) single-direction filtering from dimension tables to the fact table.

---

## Key Findings

- **Overall Volume:** Across `270K` total athlete participations and `136K` unique athletes, approximately `40K` medals (`13K` Gold, `13K` Silver, `13K` Bronze) were awarded, representing an overall medal win rate of `~15%`.
- **Top Performing Nations:** The **United States**, **Soviet Union**, **Germany**, **Great Britain**, and **France** lead historical cumulative medal counts.
- **Highest-Yield Sports:** **Athletics**, **Gymnastics**, and **Swimming** account for the largest share of total medals and athlete participations.
- **Athlete Profile:** The average Olympic competitor is **25.41 years old**, **175.26 cm** tall, and weighs **70.51 kg**.
- **Gender Growth:** Historical trends show a sharp, consistent rise in female athlete participation across modern Olympic Games.

---

## Files & Repository Structure

```text
Global-Olympic-Analytics-Report/
├── README.md
├── Global_Olympic_Analytics_Report.pbix
├── Global_Olympic_Analytics_Report.pdf
├── Data/
│   └── dataset_notes.md
├── Documentation/
│   └── Data_Cleaning_and_DAX_Notes.md
└── Images/
    ├── 01_olympic_medal_performance_overview.png
    ├── 02_athlete_analysis.png
    ├── 03_country_and_games_medal_analysis.png
    └── 04_count_of_medal_by_noc.png
