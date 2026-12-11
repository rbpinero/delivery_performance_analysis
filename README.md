<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:FF595E,20:FF924C,40:FFCA3A,60:8AC926,80:1982C4,100:6A4C93&height=190&section=header&text=Delivery%20Performance%20Analysis&fontSize=40&fontColor=ffffff&fontAlignY=45" width="100%" alt="Delivery Performance Analysis"/>

![Looker Studio](https://img.shields.io/badge/Looker_Studio-4285F4?style=flat-square&logo=google&logoColor=white)
![Data Blending](https://img.shields.io/badge/Data_Blending-34A853?style=flat-square&logo=googleanalytics&logoColor=white)
![Logistics Analytics](https://img.shields.io/badge/Logistics_Analytics-FBBC05?style=flat-square&logo=googlesheets&logoColor=black)

</div>

<div align="center">
  <h3><em>Interactive Looker Studio business intelligence dashboard evaluating retail logistics operations, store unloading turnaround times, manual scanning rates, product damage and returns across U.S. warehouses and stores from January to June 2020.</em></h3>
  <br>
  <a href="https://datastudio.google.com/u/1/reporting/4f903f51-e217-419f-934b-22c7ccf1fdb0/page/yYbXF">
    <img src="https://img.shields.io/badge/Explore_Live_Interactive_Dashboard-4285F4?style=flat-square&logo=google&logoColor=white" alt="Live Dashboard"/>
  </a>
</div>

---

## Project Overview

This project analyzes 7,087 retail deliveries across 50 stores and multiple regional distribution hubs (including Knoxville, San Antonio, Utica, Columbus, Bryan, Humble, Dallas and Miami) during the first half of 2020.

The objective was to track delivery cadence, evaluate in-store truck turnaround times and diagnose operational bottlenecks driving high damage and return rates across stores and warehouses.

## Business Problem

### How can retail logistics teams reduce in-store turnaround times, product damage and return rates across distribution hubs?

Monitoring delivery volumes, scanning methods and incident rates enables supply chain leaders to identify underperforming routes, improve warehouse handling standards and streamline store receiving processes.

---

## Dataset

### Integrated Sources

* **Delivery Integrated (`Delivery_integrated`):** 7,087 shipment and invoice records containing arrival and departure timestamps, match methods (manual vs. automated scanning), delivery counts, damages and returns.
* **Warehouses (`Warehouse.csv`):** Warehouse identifiers, geographic locations and short codes (`Warehouse ID`, `Warehouse location`, `Warehouse short code`).
* **Stores (`Stores.csv`):** Retail destination identifiers and store names (`Store ID`, `Store name`).

### Blended Analytical View (`Delivery complete`)

* **Dimensions:** `Invoice No`, `Store ID`, `Store name`, `Warehouse ID`, `Match method`, `Date of arrival at store`, `Date of departure from store`, `Month`
* **Metrics & Calculated Fields:** `Total deliveries`, `Average deliveries per day`, `Time spent in store (minutes)`, `Damage`, `Damage rate`, `Returns collected`, `Return rate`

---

## Tools & Methodology

* **Stack:** Looker Studio (Google Data Studio), Data Blending & Calculated Fields, Excel / CSV Data Preparation

### Data Integration & Blending

* Connected transactional delivery logs (`Delivery_integrated`) with master dimension tables (`Warehouse.csv` and `Stores.csv`) into a unified analytical data source (`Delivery complete`).
* Standardized arrival and departure timestamps to calculate in-store dwell durations and track monthly and weekday dispatch trends.

### KPI Engineering

Developed custom calculated metrics in Looker Studio to monitor operational throughput and quality:

* **Volume & Cadence:** `Total deliveries`, `Average deliveries per day`
* **Turnaround Efficiency:** `Time spent in store (minutes)`
* **Quality & Reverse Logistics:** `Damage rate` (`49.43%`), `Return rate` (`49.53%`), `Manual scanning` rate (`49.54%`)

### Dashboard Development

Designed a three-page interactive executive report with global filters (`Month`, `Store name`, `Warehouse location`) covering:

1. **Overall Delivery Performance:** Executive KPIs, monthly delivery trends and weekday averages.
2. **Damage and Return Analysis:** Incident volume, monthly rates, store-level correlation scatter plots and top 10 highest-return stores.
3. **Store and Warehouse Performance:** In-store truck dwell time distribution and a granular 50-store performance heatmap table.

---

## Key Findings & KPIs

### Logistics & Operational Insights

* **Consistent daily dispatch:** Monthly deliveries peaked in **January (~1.21K)** and dipped in **April (~1.14K)**, while daily throughput remained steady across all seven days of the week, averaging **37.27 to 40.23 deliveries per day**, with **Thursday** recording the highest average volume.
* **High incidence of damages and returns:** Nearly half of all shipments experienced an incident or manual intervention: **3,503 damaged packages (49.43%)**, **3,510 returns collected (49.53%)** and **49.54% manual scanning**, pointing to clear opportunities to improve barcode automation and transit packaging.
* **Store-level hotspots:** **San Diego (58%)**, **Bismarck (57%)**, **Saint Petersburg (56%)** and **Las Cruces (56%)** recorded the highest return rates among all 50 stores, whereas stores like **Buffalo** and **San Jose** maintained lower damage rates (**43%**).
* **Clustered turnaround times:** Average truck dwell time across stores centered tightly around **29.74 minutes** (mostly ranging between 27 and 33 minutes), showing standardized unloading windows regardless of store delivery volume (115 to 135+ deliveries per store).

### Headline Metrics

* **Total Deliveries:** 7,087 (7.1K)
* **Average Time in Store:** 29.74 minutes
* **Total Damaged Packages:** 3,503 (**49.43%** Damage Rate)
* **Total Returns Collected:** 3,510 (**49.53%** Return Rate)
* **Manual Scanning Rate:** 49.54%

---

## Project Outcomes

The dashboard supports logistics and operations managers in:

* Prioritizing quality audits and packaging improvements on high-return routes (such as San Diego, Bismarck and Saint Petersburg)
* Reducing reliance on manual scanning (`49.54%`) to speed up receiving workflows and minimize human entry errors
* Benchmarking store-level unloading times and incident rates across regional warehouse hubs

---

## Repository Contents

| Resource | Description |
| :--- | :--- |
| [Live Data Studio Report](https://datastudio.google.com/u/1/reporting/4f903f51-e217-419f-934b-22c7ccf1fdb0/page/yYbXF) | Interactive 3-page online dashboard with dynamic filtering |
| [Datasets](datasets/) | Source datasets (`Warehouse.csv`, `Stores.csv` and `Delivery_integrated`) |
| [Dashboard and Data Modeling](screenshots/) | Blended data schema and dashboard page previews shown below |

---

## Data Sources & Dashboard Preview

### Data Blending & Fields Structure

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>Raw Data Sources</h3>
      <img src="screenshots/Data_tables_1.png" width="100%" height="260" alt="Data Sources"/>
    </td>
    <td width="50%" valign="top">
      <h3>Blended View (Delivery complete)</h3>
      <img src="screenshots/Data_tables_2.png" width="100%" height="260" alt="Blended Fields"/>
    </td>
  </tr>
</table>

### Interactive Dashboard Pages

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>1. Overall Delivery Performance</h3>
      <img src="screenshots/dashboard_overview.png" width="100%" height="230" alt="Overall Performance"/>
    </td>
    <td width="50%" valign="top">
      <h3>2. Damage and Return Analysis</h3>
      <img src="screenshots/dashboard_damage_and_returns.png" width="100%" height="230" alt="Damage and Returns"/>
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center" valign="top">
      <h3>3. Store & Warehouse Performance</h3>
      <img src="screenshots/dashboard_stores_and_warehouses.png" width="75%" alt="Store and Warehouse Performance"/>
    </td>
  </tr>
</table>

---

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/rociobpinero)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/rbpinero)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:rbpinero@gmail.com)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:FF595E,20:FF924C,40:FFCA3A,60:8AC926,80:1982C4,100:6A4C93&height=90&section=footer" width="100%" alt="Footer"/>

</div>
