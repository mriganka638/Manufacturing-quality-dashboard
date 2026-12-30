# Manufacturing Quality & Supply Chain Analytics Dashboard

Built by **Mriganka Raj Sarma** | Excel & Power BI Portfolio Project

An interactive quality control and supply chain analytics project analyzing **3,240 production batches** using **Microsoft Excel** (PivotTables, PivotCharts, Slicers, dynamic KPI formulas) and **Microsoft Power BI Desktop** (Key Influencers, Decomposition Tree, interactive cross-filtering).

---

## Power BI Dashboard
![Power BI Manufacturing Quality Dashboard](powerbi-dashboard.png)

## Excel PivotTable & PivotChart Dashboard
![Excel Dark-Glass Pivot Dashboard](excel-dashboard.png)

---

## Headline KPIs (Full Dataset)
| Metric | Value |
| :--- | :--- |
| Total Production Batches | 3,240 |
| High Defect Batch % | 84.04% (2,723 batches) |
| Avg. Defect Rate | 2.75 |
| Avg. Delivery Delay | 2.56 Days |

## Key Insights
* **Maintenance hours drive defect risk far more than delivery delays:** High-defect batch share jumps from **71.20%** (Low: 0–8h) to **87.48%** (Medium: 9–16h) and **96.38%** (High: 17+h).
* **Delivery delay shows minimal impact on defect rate:** High-defect share stays nearly flat across **On Time (0–1d): 83.99%**, **Minor Delay (2–3d): 83.72%**, and **Severe Delay (4+d): 84.40%**.
* **AI Risk Drivers (Power BI Key Influencers):** A batch is **1.37x** more likely to be High Defect when `MaintenanceHours` is more than 10, and **1.21x** more likely when `ProductionVolume` is more than 802.
* **Supplier Tier Breakdown:** High-defect share sits at **85.70%** for Tier 1 (High), **82.12%** for Tier 2 (Medium), and **82.87%** for Tier 3 (Low).

## Files Included
* `Manufacturing_Quality_PowerBI.pbix` — Interactive Power BI Desktop report
* `manufacturing_dashboard_dark_glass.xlsx` — Raw dataset (`Table1`), 3 styled PivotTables, 3 PivotCharts, dynamic KPIs, and interactive `Defect label` slicer
* `powerbi-dashboard.png` & `excel-dashboard.png` — Static dashboard previews

## How to Open the Interactive Files
1. Click `Manufacturing_Quality_PowerBI.pbix` or `manufacturing_dashboard_dark_glass.xlsx` in the file list above.
2. Click the **Download raw file** button (down-arrow icon) on the right side.
3. Open locally in **Power BI Desktop** (`.pbix`) or **Microsoft Excel** (`.xlsx`) to use all slicers and cross-filters.
