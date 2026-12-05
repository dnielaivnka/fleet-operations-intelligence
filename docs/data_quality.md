# Data Quality Assessment

**Source file:** `data/raw/mfg008_logistics.csv` with 3,000 shipments, 128 columns, shipment dates from 2020-01-01 to 2024-12-30.
**Tools:** Excel for the first inspection and rule checks ([`Fleet_Data_Inspection.xlsx`](../data/Fleet_Data_Inspection.xlsx)) and Power Query for the fixes ([`expressions.tmdl`](../powerbi/FleetOps.SemanticModel/definition/expressions.tmdl), query `Stg_Shipments`).

## 1. Profiling summary

| Item | Result |
|---|---|
| Records / columns | 3,000 / 128 |
| Unique `shipment_id` | 3,000 (no duplicates) |
| Fully duplicated rows | 0 |
| Columns with blanks | 24 (mostly last-mile, temperature, exception and return fields, which only apply to some shipments) |
| Fully empty column | `incoterm` (3,000 blanks) |
| Countries | US only (18 cities) |
| Carriers / vehicles | 30 carriers, 290 vehicles (274 in road scope) |

The full profile of every column (type, blanks, distinct values, min / max, examples) is in the `Column_Profile` sheet.

## 2. Quality checks and actions

| # | Check | Result | Assessment | Action in Power Query |
|---|---|---|---|---|
| 1 | Duplicate `shipment_id` | 0 | OK | The fact query raises an error if a duplicate key ever appears. |
| 2 | Blank `actual_delivery_date` | 39 | 38 are failed or lost shipments, which is valid. 1 is `delivered_late` with no date. | Blank converted to null and kept, not imputed. On-time status comes from the official flag, not from the dates. |
| 3 | `freight_cost_variance_usd` is never negative | 12 shipments cost less than planned, but the column shows a positive value | **Issue:** the raw column is an absolute value, so it hides savings | Raw column not loaded. `cost_variance_usd = actual - planned` recalculated with its sign. |
| 4 | `freight_cost_variance_usd` ≠ \|actual - planned\| | 39 records | **Issue:** the raw variance does not match its source columns | Same fix as #3. Variance always derives from the two cost columns. |
| 5 | `delivered_late` with negative `days_early_or_late` | 5 | **Issue:** contradicts the status | `days_late` floored at 0. |
| 6 | `days_early_or_late` vs date difference | 25 records disagree | Small inconsistency between the date fields and the status | Status and on-time flag treated as the system of record. Documented as a limitation. |
| 7 | Cost ≤ 0, payload > capacity, utilization > 100% | 0 / 0 / 0 | OK | None. |
| 8 | `fuel_consumption_litres` = 0 | 207 | All 207 are electric vehicles, which is valid | Excluded from `Fuel per 100 km` so the average is not understated. |
| 9 | `customs_clearance_hours` > 0 while customs not required | 17 | Inconsistent | Column not loaded (not used in the analysis). |
| 10 | Blank `driver_id` | 420 | All are air, ocean or rail records | Removed by the scope filter. |
| 11 | `carrier_tier` per carrier | 9 carriers have more than one tier | Tier is a per-shipment contract attribute, not a carrier attribute | Kept in the fact table, not in `Dim_Carrier`. |
| 12 | Dimension key uniqueness | `carrier_type` constant per carrier. Vehicle type, capacity, fuel and age constant per vehicle. | OK | `Dim_Carrier` and `Dim_Vehicle` queries raise an error if a key is duplicated. |

## 3. Scope decision

| Transport mode | Shipments | In scope |
|---|---|---|
| Road FTL | 886 | Yes |
| Road LTL | 749 | Yes |
| Parcel | 642 | Yes |
| Courier | 303 | Yes |
| Air | 153 | No |
| Ocean | 138 | No |
| Rail | 129 | No |

Air, ocean and rail shipments (420) are excluded. They are not operated by the road fleet, they have no driver, and their cost structure (median air shipment ≈ $103K) would distort cost-per-shipment and cost-per-km benchmarks. **Analysis base: 2,580 road shipments.**

## 4. Transformations (Power Query, `Stg_Shipments`)

1. Load CSV (UTF-8) and promote headers.
2. Keep 39 of 128 columns that are needed for delivery, cost and fleet analysis.
3. Convert blank text to null for `actual_delivery_date`.
4. Set data types using the en-US culture (ISO dates, dot decimals).
5. Filter to road fleet modes.
6. Add `cost_variance_usd` (signed), `days_late`, `carrier_tier_group` (Spot vs Contracted / Approved) and `load_factor_sort`.
7. Make labels readable (`less_than_truckload` → `Less Than Truckload`, `New_York_US` → `New York`, `tier3_spot` → `Tier 3 Spot`).
8. Rename columns to business names (`freight_cost_usd` → `actual_freight_cost_usd`, `spot_vs_contract_flag` → `pricing_type`).

`Fact_Shipment`, `Dim_Carrier`, `Dim_Vehicle` and `Dim_Date` all reference this one staging query, so every table gets the same cleaning and scope rules.

## 5. Reconciliation

Each headline KPI is recalculated in Excel directly from the raw data, using the same rules as Power Query and DAX (`Reconciliation` sheet). The yellow column holds the value shown on the dashboard (no slicers applied), and the `Match` column compares both at the precision Power BI displays. All 12 KPIs match.

| Metric | Expected value (Excel, raw data) |
|---|---|
| Total Shipments | 2,580 |
| On-Time Shipments / Late Shipments | 2,188 / 392 |
| On-Time Rate | 84.8% |
| Actual Cost | $7,428,343 |
| Planned Cost | $6,900,025 |
| Cost Variance | $528,318 (+7.66%) |
| Cost per Shipment | $2,879 |
| Cost per km | $5.07 |
| Avg Weight Utilization | 60.4% |
| Empty Run Rate | 9.7% |
| Spot Share of Late Shipments | 41.1% |

Row count check: 3,000 raw rows − 420 out of scope = 2,580 rows in `Fact_Shipment`.

## 6. Known limitations

- The data is **synthetic** (a simulated business case). Patterns describe this dataset, not a real company.
- 25 records have date fields that disagree with their status (check #6). These are under 1% of records, so the headline rates do not change materially.
- No cost breakdown below freight level (accessorial, fuel surcharge and detention were left out to keep the cost definition consistent with the planned figure).
