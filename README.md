# Fleet Operations Intelligence
### Delivery Performance, Cost Efficiency & Operational Decision Support (Power BI)

An end-to-end Business Intelligence project on road-fleet operations. Raw shipment records go through Excel inspection, Power Query cleaning, a star-schema model and DAX KPIs, and end in a three-page Power BI report. Each page answers one business question with a specific insight and an action.

> **Simulated business case.** The data is synthetic logistics data (XpertSystems MFG-008 sample, CC BY-NC 4.0). Findings show the analysis method and do not describe a real company.

---

## Key results

| | Executive Overview | Delivery Performance | Cost & Efficiency |
|---|---|---|---|
| **Business question** | Is the fleet meeting its on-time and budget targets, and when does it slip? | Which carriers drive late deliveries? | Where does the cost overrun come from, and how well is the fleet loaded? |
| **Insight** | Nov-Dec on-time rate drops to **74.8%** (vs 86.8%) and cost runs **+30.5%** over plan. These two months carry 16% of shipments but **62% of the overrun**. | Spot carriers handle **21.8%** of shipments but **41.1%** of late deliveries (71.4% vs 88.6% on time). | Dynamic pricing is **10.2%** of shipments but **31.6%** of the overrun. FTL trips are only **52.9%** loaded, and **20.4%** are empty runs. |
| **Recommendation** | Plan peak capacity and rates in Q3, with a separate Nov-Dec budget baseline. | Move time-critical service levels to contracted / Tier 1 carriers, and put the 6 carriers below 76% on a scorecard. | Convert dynamic-pricing lanes to contract rates. Add backhaul matching and FTL load consolidation. |

Full analysis chain (question → analysis → evidence → insight → implication → recommendation): [docs/insights_recommendations.md](docs/insights_recommendations.md)

---

## Dashboard

**1. Executive Overview**: shipment KPIs, monthly on-time and cost variance, quarterly planned vs actual cost
![Executive Overview](images/01_executive_overview.png)

**2. Delivery Performance**: on-time rate by carrier tier, volume vs late share, quarterly trend, carrier scorecard
![Delivery Performance](images/02_delivery_performance.png)

**3. Cost & Operational Efficiency**: cost variance by pricing type, overrun share, load-factor mix, vehicle efficiency
![Cost & Efficiency](images/03_cost_efficiency.png)

---

## Workflow

| Step | Tool | Output |
|---|---|---|
| 1. Data understanding & profiling | Excel | Column profile of all 128 fields, 18 rule-based quality checks |
| 2. Cleaning & transformation | Power Query (M) | One staging query, scope filter, recalculated variance, readable labels |
| 3. Data modeling | Power BI | Star schema: `Fact_Shipment` + `Dim_Date`, `Dim_Carrier`, `Dim_Vehicle` |
| 4. KPI development | DAX | 41 measures in 6 display folders |
| 5. Validation | Excel + Power BI | KPIs reconciled against raw data, key-uniqueness checks in queries |
| 6. Dashboard & insight | Power BI | 3 report pages, each with a business question, insight and recommendation |

## Data

| Item | Detail |
|---|---|
| Source | XpertSystems MFG-008 logistics sample ([Hugging Face](https://huggingface.co/datasets/xpertsystems/mfg008-sample)), CC BY-NC 4.0 |
| Raw size | 3,000 shipments × 128 columns, 2020-01-01 to 2024-12-30, US domestic |
| Analysis scope | **2,580 road-fleet shipments** (Road FTL, Road LTL, Parcel, Courier). Air, ocean and rail (420) excluded: not fleet-operated, and their cost per km is not comparable. |
| Entities | 30 carriers, 274 vehicles, 7 vehicle types |

## Data quality highlights

| Issue found | Fix |
|---|---|
| Raw `freight_cost_variance_usd` is always positive, and 39 rows do not match actual − planned | Variance recalculated with its sign from the two cost columns |
| 39 shipments without an actual delivery date (38 failed or lost) | Kept as null. On-time status taken from the official flag |
| 5 `delivered_late` records with negative days late | `days_late` floored at 0 |
| 207 trips with 0 L fuel (all electric vehicles) | Excluded from `Fuel per 100 km` |
| Carrier tier changes between shipments for 9 carriers | Tier kept as a shipment attribute in the fact table |

Details: [docs/data_quality.md](docs/data_quality.md)

## Data model

```mermaid
erDiagram
    Dim_Date ||--o{ Fact_Shipment : shipment_date
    Dim_Carrier ||--o{ Fact_Shipment : carrier_id
    Dim_Vehicle ||--o{ Fact_Shipment : vehicle_id
```

One-to-many, single-direction relationships. Design decisions: [docs/data_model.md](docs/data_model.md)

## Core KPIs

| KPI | DAX | Value |
|---|---|---|
| On-Time Rate | `DIVIDE ( [On-Time Shipments], [Total Shipments] )` | 84.8% |
| Cost Variance % | `DIVIDE ( [Actual Cost] - [Planned Cost], [Planned Cost] )` | +7.7% |
| Cost per km | `DIVIDE ( [Actual Cost], SUM ( Fact_Shipment[actual_distance_km] ) )` | $5.07 |
| Spot Share of Late Shipments | `DIVIDE ( CALCULATE ( [Late Shipments], Fact_Shipment[carrier_tier_group] = "Spot" ), [Late Shipments] )` | 41.1% |
| Empty Run Rate | `DIVIDE ( CALCULATE ( [Total Shipments], Fact_Shipment[load_factor_class] = "Empty Run" ), [Total Shipments] )` | 9.7% |

All 41 measures with definitions and expected values: [docs/dax_measures.md](docs/dax_measures.md)

## Repository structure

```
fleet-operations-intelligence/
├── data/
│   ├── raw/mfg008_logistics.csv        # source data (unchanged)
│   └── Fleet_Data_Inspection.xlsx      # profile, quality checks, reconciliation, dictionary
├── powerbi/
│   ├── FleetOps.pbip                   # open this in Power BI Desktop
│   ├── FleetOps.pbix                   # packaged report
│   ├── FleetOps.SemanticModel/         # Power Query, relationships, DAX (TMDL)
│   └── FleetOps.Report/                # report pages, visuals, theme (PBIR)
├── docs/
│   ├── data_quality.md
│   ├── data_model.md
│   ├── dax_measures.md
│   └── insights_recommendations.md
├── images/                             # dashboard screenshots
└── presentation/Fleet_Operations_Intelligence.pptx
```

## How to run

1. Install the latest **Power BI Desktop**.
2. Clone the repository, or download it as a ZIP and extract it.
3. Open `powerbi/FleetOps.pbip`.
4. **Transform data → Edit parameters → `DataFolder`**: set it to the full path of `data/raw/` on your machine, ending with `\`.
5. Click **Refresh**.
6. Check the result: with no slicers, Total Shipments = 2,580 and On-Time Rate = 84.8% (see the `Reconciliation` sheet in the Excel file).

## Tools

Microsoft Excel · Power Query (M) · Power BI Desktop · DAX · TMDL / PBIR (Power BI Project format) · Git & GitHub
