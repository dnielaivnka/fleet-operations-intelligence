# DAX Measure Dictionary

All measures live in `Fact_Shipment` and are grouped in display folders. Source: [`Fact_Shipment.tmdl`](../powerbi/FleetOps.SemanticModel/definition/tables/Fact_Shipment.tmdl).

**Expected value** = result with no slicers applied (road fleet, 2020-2024). The same numbers are recalculated from the raw data in the `Reconciliation` sheet of [`Fleet_Data_Inspection.xlsx`](../data/Fleet_Data_Inspection.xlsx).

## Design rules

- Base measures (`Total Shipments`, `Actual Cost`, `Planned Cost`) are reused by every ratio, so each business rule is defined once.
- Ratios use `DIVIDE` to return blank instead of an error when the denominator is zero.
- Shares use `ALLSELECTED ( Fact_Shipment )` as the denominator, so they respect slicers but sum to 100% inside a visual.
- `Late Shipments` = every shipment not flagged on time (delivered late, failed, lost or returned).
- `OTD Target` (90%) is a business assumption used for the gap calculation, not a value from the dataset.

## Volume

| Measure | Definition | Format | Expected value |
|---|---|---|---|
| **Total Shipments** | Number of road-fleet shipments in the current filter context. | `#,0` | 2,580 |
| **On-Time Shipments** | Shipments flagged on time (delivered on or before the promised date). | `#,0` | 2,188 |
| **Late Shipments** | Shipments not on time: delivered late, failed, lost or returned. | `#,0` | 392 |
| **Active Vehicles** | Distinct vehicles used. | `#,0` | 274 |
| **Active Carriers** | Distinct carriers used. | `#,0` | 30 |
| **Share of Shipments** | Shipments in the current category as a share of all selected shipments. | `0.0%` | - |

**Total Shipments**
```dax
Total Shipments = COUNTROWS ( Fact_Shipment )
```
**On-Time Shipments**
```dax
On-Time Shipments = CALCULATE ( [Total Shipments], Fact_Shipment[is_on_time] = TRUE () )
```
**Late Shipments**
```dax
Late Shipments = CALCULATE ( [Total Shipments], Fact_Shipment[is_on_time] = FALSE () )
```
**Active Vehicles**
```dax
Active Vehicles = DISTINCTCOUNT ( Fact_Shipment[vehicle_id] )
```
**Active Carriers**
```dax
Active Carriers = DISTINCTCOUNT ( Fact_Shipment[carrier_id] )
```
**Share of Shipments**
```dax
Share of Shipments = DIVIDE ( [Total Shipments], CALCULATE ( [Total Shipments], ALLSELECTED ( Fact_Shipment ) ) )
```

## Delivery Performance

| Measure | Definition | Format | Expected value |
|---|---|---|---|
| **On-Time Rate** | On-time delivery rate (OTD). | `0.0%` | 84.8% |
| **OTD Target** | Service target used for the gap calculation (business assumption). | `0%` | - |
| **OTD Gap (pt)** | Gap to target in percentage points. | `+0.0;-0.0;0.0` | -5.2 |
| **Share of Late Shipments** | Late shipments in the current category as a share of all selected late shipments. | `0.0%` | - |
| **Spot Share of Late Shipments** | Share of late shipments handled by spot carriers. | `0.0%` | 41.1% |
| **Spot Share of Shipments** | Share of shipments handled by spot carriers. | `0.0%` | 21.8% |
| **Avg Days Late** | Average days past the promised date, delivered-late shipments only. | `0.0` | 3.0 |
| **Avg Transit Variance (h)** | Average actual minus planned transit hours. | `0.0` | 3.6 |
| **SLA Compliance Rate** | Share of shipments meeting the SLA. | `0.0%` | - |

**On-Time Rate**
```dax
On-Time Rate = DIVIDE ( [On-Time Shipments], [Total Shipments] )
```
**OTD Target**
```dax
OTD Target = 0.90
```
**OTD Gap (pt)**
```dax
OTD Gap (pt) = ( [On-Time Rate] - [OTD Target] ) * 100
```
**Share of Late Shipments**
```dax
Share of Late Shipments = DIVIDE ( [Late Shipments], CALCULATE ( [Late Shipments], ALLSELECTED ( Fact_Shipment ) ) )
```
**Spot Share of Late Shipments**
```dax
Spot Share of Late Shipments = DIVIDE ( CALCULATE ( [Late Shipments], Fact_Shipment[carrier_tier_group] = "Spot" ), [Late Shipments] )
```
**Spot Share of Shipments**
```dax
Spot Share of Shipments = DIVIDE ( CALCULATE ( [Total Shipments], Fact_Shipment[carrier_tier_group] = "Spot" ), [Total Shipments] )
```
**Avg Days Late**
```dax
Avg Days Late = AVERAGE ( Fact_Shipment[days_late] )
```
**Avg Transit Variance (h)**
```dax
Avg Transit Variance (h) = AVERAGE ( Fact_Shipment[transit_time_variance_hours] )
```
**SLA Compliance Rate**
```dax
SLA Compliance Rate = DIVIDE ( CALCULATE ( [Total Shipments], Fact_Shipment[is_sla_compliant] = TRUE () ), [Total Shipments] )
```

## Cost

| Measure | Definition | Format | Expected value |
|---|---|---|---|
| **Actual Cost** | Actual freight cost (USD). | `\$#,0` | $7,428,343 |
| **Planned Cost** | Planned freight cost (USD). | `\$#,0` | $6,900,025 |
| **Cost Variance** | Actual minus planned cost. Positive = over budget. | `\$#,0;-\$#,0` | $528,318 |
| **Cost Variance %** | Cost variance relative to plan. | `+0.0%;-0.0%;0.0%` | +7.7% |
| **Share of Cost Overrun** | Category share of total cost variance in the selection. | `0.0%` | - |
| **Cost per Shipment** | Average actual freight cost per shipment. | `\$#,0` | $2,879 |
| **Cost per km** | Actual freight cost per actual km driven. | `\$#,0.00` | $5.07 |

**Actual Cost**
```dax
Actual Cost = SUM ( Fact_Shipment[actual_freight_cost_usd] )
```
**Planned Cost**
```dax
Planned Cost = SUM ( Fact_Shipment[planned_freight_cost_usd] )
```
**Cost Variance**
```dax
Cost Variance = [Actual Cost] - [Planned Cost]
```
**Cost Variance %**
```dax
Cost Variance % = DIVIDE ( [Cost Variance], [Planned Cost] )
```
**Share of Cost Overrun**
```dax
Share of Cost Overrun = DIVIDE ( [Cost Variance], CALCULATE ( [Cost Variance], ALLSELECTED ( Fact_Shipment ) ) )
```
**Cost per Shipment**
```dax
Cost per Shipment = DIVIDE ( [Actual Cost], [Total Shipments] )
```
**Cost per km**
```dax
Cost per km = DIVIDE ( [Actual Cost], SUM ( Fact_Shipment[actual_distance_km] ) )
```

## Fleet Efficiency

| Measure | Definition | Format | Expected value |
|---|---|---|---|
| **Avg Weight Utilization** | Average payload weight as a share of vehicle capacity. | `0.0%` | 60.4% |
| **Empty Run Rate** | Share of trips classified as empty runs (0-5% load). | `0.0%` | 9.7% |
| **Fuel per 100 km** | Litres of fuel per 100 km for fuel-powered vehicles (electric vehicles record 0 L and are excluded). | `0.0` | 25.8 |
| **Total Distance (km)** | Actual distance driven. | `#,0` | - |

**Avg Weight Utilization**
```dax
Avg Weight Utilization = DIVIDE ( AVERAGE ( Fact_Shipment[weight_utilization_pct] ), 100 )
```
**Empty Run Rate**
```dax
Empty Run Rate = DIVIDE ( CALCULATE ( [Total Shipments], Fact_Shipment[load_factor_class] = "Empty Run" ), [Total Shipments] )
```
**Fuel per 100 km**
```dax
Fuel per 100 km =
CALCULATE (
    DIVIDE ( SUM ( Fact_Shipment[fuel_consumption_litres] ), SUM ( Fact_Shipment[actual_distance_km] ) ) * 100,
    Dim_Vehicle[fuel_type] <> "Electric"
)
```
**Total Distance (km)**
```dax
Total Distance (km) = SUM ( Fact_Shipment[actual_distance_km] )
```

## KPI Card Labels

| Measure | DAX | Purpose |
|---|---|---|
| Label Fleet Size | `FORMAT ( [Active Vehicles], "#,0" ) & " vehicles  \|  " & FORMAT ( [Active Carriers], "#,0" ) & " carriers"` | Dynamic subtitle text for a KPI card. |
| Label OTD Target | `"Target " & FORMAT ( [OTD Target], "0%" ) & "  \|  Gap " & FORMAT ( [OTD Gap (pt)], "+0.0;-0.0" ) & " pt"` | Dynamic subtitle text for a KPI card. |
| Label Planned Cost | `"Planned $" & FORMAT ( [Planned Cost] / 1000000, "0.00" ) & "M"` | Dynamic subtitle text for a KPI card. |
| Label Variance Amount | `FORMAT ( [Cost Variance] / 1000, "+$#,0;-$#,0" ) & "K vs plan"` | Dynamic subtitle text for a KPI card. |
| Label Variance Pct | `FORMAT ( [Cost Variance %], "+0.0%;-0.0%" ) & " vs plan"` | Dynamic subtitle text for a KPI card. |
| Label Cost per km | `FORMAT ( [Cost per km], "$0.00" ) & " per km"` | Dynamic subtitle text for a KPI card. |
| Label Late Share | `FORMAT ( DIVIDE ( [Late Shipments], [Total Shipments] ), "0.0%" ) & " of shipments"` | Dynamic subtitle text for a KPI card. |
| Label Spot Volume | `"Spot carriers: " & FORMAT ( [Spot Share of Shipments], "0.0%" ) & " of volume"` | Dynamic subtitle text for a KPI card. |
| Label Fuel | `FORMAT ( [Fuel per 100 km], "0.0" ) & " L fuel per 100 km"` | Dynamic subtitle text for a KPI card. |
| Label Empty Run | `"Empty run rate " & FORMAT ( [Empty Run Rate], "0.0%" )` | Dynamic subtitle text for a KPI card. |
| Label Static Days | `"Delivered-late shipments"` | Dynamic subtitle text for a KPI card. |
| Label Static Transit | `"Hours above planned transit"` | Dynamic subtitle text for a KPI card. |

## Conditional Formatting

| Measure | DAX | Purpose |
|---|---|---|
| Color OTD | `IF ( [On-Time Rate] < 0.80, "#C93A31", "#1F5FBF" )` | Red when on-time rate is below 80%. |
| Color Cost Variance | `IF ( [Cost Variance %] > 0.15, "#C93A31", "#1F5FBF" )` | Red when cost runs more than 15% over plan. |
| Color Utilization | `IF ( [Avg Weight Utilization] < 0.55, "#C93A31", "#1F5FBF" )` | Red when average weight utilization is below 55%. |
