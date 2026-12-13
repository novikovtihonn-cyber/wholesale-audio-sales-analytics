# Wholesale Audio Equipment Sales: End-to-End Data Analysis

## 📌 Project Overview
An end-to-end analytical case study for **Karpov Sound**, a wholesale audio equipment distributor. With the main DWH temporarily unavailable, raw operational backups were stored across nested date, manager, and product-category directories. 

The goal was to build an automated Python ingestion pipeline, investigate a sudden spike in daily orders, calculate monthly revenue metrics in RUB using daily USD exchange rates, audit brand assortment efficiency, and evaluate sales manager performance.

## 🛠 Tech Stack
* **Python 3**
* **OS** (`os.walk`, `os.path.join` for automated discovery across nested directories)
* **Pandas** (multi-source ETL, data merging, pivot tables, time-series aggregation, cohort/anomaly matching)
* **Seaborn & Matplotlib** (multi-panel time-series dynamics, order status breakdowns, and manager KPI bar charts)

## 🔍 Key Business Findings

### 1. Automated Multi-Directory ETL
* Recursively parsed nested backup folders (`orders/<date>/<manager>/` and `products/<category>/`), consolidating raw CSV files into clean master tables (`df_orders`, `df_order_status`, `df_products`) and enriching records with `date`, `manager`, and `category` metadata from directory paths.

### 2. Order Dynamics & CRM Outage Investigation
* **Overall Cancellation Rate:** **11%** of all orders were canceled (`37` canceled vs. `309` confirmed).
* **Root Cause of the March 14 Surge:** Order volume dropped sharply on **March 13** (19 canceled orders vs. only 5 confirmed) and spiked to a monthly peak of **34 confirmed orders on March 14**. Cross-matching canceled orders from March 13 against confirmed orders on March 14 (by `client_id`, `manager`, unique SKU count, and total quantity) revealed that **47.06% (16 of 34)** of March 14 orders were exact re-submissions of failed March 13 orders—pointing to a **CRM confirmation outage** rather than a marketing spike.
* **No Confirmed Orders:** **March 9** had zero confirmed orders (`0` confirmed, `1` canceled).

### 3. Revenue & Currency Metrics (USD → RUB)
* Integrated daily USD/RUB exchange rates (`usd_rate.txt`, monthly average **91.7 RUB/USD**) to convert USD catalog prices into RUB transaction revenue.
* **Total Confirmed Revenue:** **2,038,231,821.56 RUB** across **309 confirmed orders**.
* **Average Order Value (AOV):** **6,596,219.49 RUB**.

### 4. Brand Performance & Assortment ("Virtual Shelf") Audit
* Customers showed interest in **121 brands** overall; **JBL** led in both revenue and order count, while **Heco** and **Klipsch** generated high revenue from fewer, higher-ticket orders.
* **Assortment Efficiency:** Out of **1,677** catalog SKUs, **1,180** were ordered at least once, while **497 (~30%)** had zero confirmed orders.
* **Underperforming Brands (>15 SKUs, >50% unsold):** **Marantz** (`86.4%` unsold), **Dali** (`73.1%`), **Pioneer** (`68.0%`), and **KEF** (`65.9%`) represent major candidates for catalog optimization.

### 5. Sales Manager Performance
* **Top Performers:** **Margarita Kamertonova** led in revenue share (**17.04%**, `48` orders), while **Viktor Trombonov** led in order share (**16.18%**, `50` orders, `15.65%` revenue).
* **Underperformers:** **Sergey Kontrabasov** (`1.40%` revenue, `1.62%` orders) and **Arkady Oktavin** (`1.46%` revenue, `1.62%` orders) showed the lowest monthly output.

## 📂 Repository Structure
* `wholesale_audio_sales_analysis.ipynb` — Full Jupyter Notebook containing the ETL pipeline, CRM anomaly analysis, currency conversion, visualizations, and business takeaways.
* `README.md` — Project summary and key analytical insights.
