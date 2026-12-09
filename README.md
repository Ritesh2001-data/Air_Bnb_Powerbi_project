# 🌍 Global Airbnb Performance Dashboard (Power BI)

An end-to-end business intelligence and visual storytelling dashboard built in **Microsoft Power BI** to analyze global Airbnb supply growth, city-level market concentration, Superhost distribution, guest ratings, review seasonality, and host verification trust signals.

> **Acknowledgment:** Completed as a guided project inspired by **Mansi Goel**.

---

## 📌 Project Overview

This interactive 3-page Power BI report explores the growth and performance of Airbnb across major global cities. It transforms raw listing and review records into executive KPIs, Pareto market-share breakdowns, seasonal travel trends, and trust verification matrices to uncover what drives supply growth and guest satisfaction.
## 🖼️ Dashboard Previews

| Page 1 | Page 2 | Page 3 |
| :---: | :---: | :---: |
| ![Page 1](dashboard_page_1.png) | ![Page 2](dashboard_page_2.png) | ![Page 3](dashboard_page_3.png) |
---

## 🗂️ Data Model & Architecture

The report is built on a relational schema linking listing attributes with customer review activity:

* **`Listings` (Core / Dimension Table):** Contains listing details, host metadata (`host_id`, `host_since`, `host_is_superhost`, `host_identity_verified`, `host_has_profile_pic`), geographic fields (`city`, `district`, `neighbourhood`, `latitude`, `longitude`), property & room types, nightly pricing, and multi-dimensional review scores.
* **`Reviews` (Fact Table):** Contains review-level transactional records (`review_id`, `listing_id`, `reviewer_id`, `date`) enriched with calculated columns for `Review Month`, `Month Number`, and `Rreviews per Reviewer`.
* **Relationship:** One-to-Many (`1:*`) from `Listings[listing_id]` to `Reviews[listing_id]`, supported by local date tables on `Listings[host_since]` and `Reviews[date]`.

---

## 📊 Dashboard Pages & Key Insights

### 1. Overview — *Platform Growth & Business Lifecycle*
* **Executive KPI Cards:** Displays total `listing` count, unique `Hosts`, total `Reviews` (formatted in thousands), along with `cities` and `Property Type` cards.
* **New Listings by Room Type & Year (`host_since`):** A multi-series line chart tracking total listings alongside `Entire place`, `Private room`, `Hotel room`, and `Shared room` trends across five lifecycle stages—**Introduction**, **Growth**, **Maturity** (peaking in 2015 before slowing in 2016–2017 due to local regulatory tightening), **Decline**, and **Reinvention** (renewed 2018 momentum halted by the 2019–2020 COVID-19 pandemic).

### 2. Ratings — *Market Share, Pricing & Guest Satisfaction*
* **Market Share by City (Pareto Combo Chart):** A line and stacked column chart comparing **`superhost listings` vs. `No superhost listings`** by city against a `Cumulative %` market-share curve (`RANKX` + cumulative listings).
  * *Key Insight:* **Paris, New York City, and Sydney** account for nearly half of all global listings and **48% of total reviews**, with Paris leading largely due to hotel room prices being roughly double those of Airbnb listings.
* **Average Price by Room Type:** Horizontal bar chart comparing `Avg price` across room categories.
* **Interactive Rating Drill-Down (Bookmarks: `Overall` vs. `Detailed`):**
  * Uses Power BI **Bookmarks** (`Overall` and `Detailed`) and toggle buttons to switch between a city-level **Overall Rating** (`Avg Rating`) column chart and a **Detailed Rating** matrix (`Accuracy`, `cleanliness`, `communication`, `Value`, and `Location`).
  * *Key Insight:* **Mexico City and Rio de Janeiro** achieve the highest overall guest ratings, whereas **Hong Kong and Istanbul** score the lowest. Across cities, *Cleanliness* and *Value for Money* consistently score lowest.

### 3. Reviews — *Seasonality, Order Frequency & Host Trust*
* **Seasonality (Ribbon Chart):** Tracks `% of Monthly Reviews` share across cities over the calendar year (`Review Month`).
  * *Key Insight:* **Paris and Rome** dominate review share from **April to August** during peak European summer travel, while **New York City** surges in **November and December** during the holiday season.
* **Review Frequency (Line & Clustered Column Combo Chart):** Evaluates customer repeat behavior by plotting `Reviewers` (columns) and `Cumulative % review frequency` (line) against `Rreviews per Reviewer`.
  * *Key Insight:* **98.8% of reviewers** wrote 3 or fewer reviews (with the vast majority reviewing only once), alongside notable outliers such as one reviewer account logging **283 reviews** (including two Bangkok listings on October 13, 2020).
* **Host Trust Matrix (2×2 KPI Grid):** Cross-tabulates `host_identity_verified` against `host_has_profile_pic` using percentage cards (`verified_profile %`, `verified_noprofile%`, `notverified_profile%`, and `notverified_noprofile %`).
  * *Key Insight:* Over two-thirds of Airbnb hosts are **fully verified with a profile picture**, and nearly all hosts provide at least one trust signal, keeping unverified/anonymous profiles to a minimum.

---

## 🧮 Key DAX Measures & Techniques

* **Dynamic Pareto & Ranking Analysis:** `city rank` (`RANKX`), `cumulative Listings`, and `Cumulative %` to evaluate geographic concentration.
* **Customer Frequency & Cumulative Distribution:** Calculated column `Rreviews per Reviewer` (`ALLEXCEPT`), `Cumulative % review frequency`, and visual-level filter measure `Show in Review Frequency Chart`.
* **Trust Segmentation Ratios:** Conditional `CALCULATE` and `DIVIDE` measures (`verified_profile %`, `verified_noprofile%`, `notverified_profile%`, `notverified_noprofile %`).
* **Interactive UX:** Custom **Bookmarks** (`Overall` / `Detailed`), ribbon charts for rank-over-time seasonality, and annotated insight callouts.

---

## 🛠️ Tools & Skills Demonstrated

* **Microsoft Power BI Desktop** (Data Modeling, Report Design, Custom Fluent2 Theme)
* **DAX (Data Analysis Expressions)** (Context transition with `ALLEXCEPT`, `RANKX`, cumulative totals, `DIVIDE`)
* **Interactive Storytelling** (Bookmarks, Combo Charts, Ribbon Charts, Matrix Tables, KPI Cards)

---

## 🚀 How to Use

1. Download or clone this repository and open `power_bi_air_bnb_dashboard.pbit` in **Microsoft Power BI Desktop**.
2. Go to **Home → Transform data → Data source settings** and update the local CSV file paths for `Listings.csv` and `Reviews.csv` to match your machine, then click **Refresh**.
3. Navigate between **Overview**, **Ratings**, and **Reviews** using the page navigation icons, and use the **Overall Rating / Detailed Rating** buttons on the *Ratings* page to switch views.
```[cite: 1]
