[README (1).md](https://github.com/user-attachments/files/29769833/README.1.md)
# Tata Motors Sales Analysis Dashboard

An interactive Power BI dashboard analyzing Tata Motors' vehicle sales performance — covering revenue trends, fuel-type mix, regional distribution, and model-wise performance — to support data-driven business decisions.



## Objective

To analyze Tata Motors' sales data and uncover actionable insights around revenue drivers, top-performing models, fuel-type demand, and regional sales patterns, enabling better business and inventory decisions.

## Dataset

* **Source**: Tata Motors vehicle sales dataset
* **Fields used**: Revenue, units sold, model, fuel type, sale price, region/location, sale date, vehicle color
* **Tool used**: Power BI Desktop

## Key Metrics (KPIs)

|Metric|Value|
|-|-|
|Total Revenue|₹151.5Bn|
|Total Units Sold|199K|
|Previous Year Revenue|₹5.68Bn|
|YoY Growth %|25.69%|
|High-Value Sales %|0.82|
|Average Selling Price|₹760K|
|Top Model|Nexon EV|

## Dashboard Features

* **KPI Cards**: At-a-glance view of total revenue, units sold, YoY growth, and average selling price
* **Revenue by Fuel Type**: Donut chart breaking down revenue share across Petrol, Electric, Diesel, Hybrid, and CNG segments
* **Top 5 Models by Revenue**: Horizontal bar chart ranking best-performing vehicle models (Nexon EV, Safari, Curvv, Altroz, Tiago EV)
* **Regional Sales Map**: Geographic visual plotting sales distribution across India
* **Revenue Trend Analysis**: Line chart comparing Total Revenue vs. Previous Year Revenue over time
* **Sales \& Units by Color**: Combo chart analyzing vehicle color preference against total units sold

## DAX \& Data Modeling

Key DAX measures built for this dashboard:

* YoY Growth % — comparing current period revenue against prior-year revenue
* Average Selling Price — total revenue divided by units sold
* High-Value Sales % — proportion of transactions above a defined price threshold
* Revenue by Fuel Type / Model — aggregated measures used across chart visuals

## Key Insights

* Petrol (34.82%) and Electric (32.01%) vehicles together account for nearly two-thirds of total revenue, showing a strong shift toward EV adoption alongside traditional fuel demand
* The Nexon EV is the top-performing model by revenue, reinforcing Tata Motors' EV strategy
* YoY revenue growth of 25.69% signals strong momentum in recent sales performance
* Sales are concentrated across key regions in India, visible through the geographic distribution map

## Tools Used

* **Power BI Desktop** — data modeling, DAX calculations, dashboard design
* **Power Query** — data transformation and cleaning

## Files in this Repository

* `dashboard1.pbix` — Power BI dashboard file
* `dashboard\_screenshot.png` — Preview image of the dashboard
* `README.md` — Project documentation

## How to View

Since Power BI (`.pbix`) files require Power BI Desktop to open interactively:

1. Download `dashboard1.pbix`
2. Open it in [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free)
3. Or view the static preview image.

## Author

Md Afaq Ali Ahmed — https://www.linkedin.com/in/afaq-ahmed-1837163aa/ | 

