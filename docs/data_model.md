# Data Model

Star schema with one fact table and three dimensions. All relationships are **one-to-many, single direction** (dimension filters fact).

```mermaid
erDiagram
    Dim_Date ||--o{ Fact_Shipment : "Date = shipment_date"
    Dim_Carrier ||--o{ Fact_Shipment : "carrier_id"
    Dim_Vehicle ||--o{ Fact_Shipment : "vehicle_id"

    Fact_Shipment {
        text shipment_id PK
        date shipment_date FK
        text carrier_id FK
        text vehicle_id FK
        text shipment_type
        text service_level
        text carrier_tier
        text carrier_tier_group
        text pricing_type
        text load_factor_class
        text delivery_status
        bool is_on_time
        int days_late
        decimal planned_freight_cost_usd
        decimal actual_freight_cost_usd
        decimal cost_variance_usd
        decimal actual_distance_km
        decimal weight_utilization_pct
        decimal fuel_consumption_litres
    }
    Dim_Date {
        date Date PK
        int Year
        text Quarter
        text Year_Quarter
        text Month
        text Year_Month
        text Season
    }
    Dim_Carrier {
        text carrier_id PK
        text carrier_type
    }
    Dim_Vehicle {
        text vehicle_id PK
        text vehicle_type
        text fuel_type
        decimal vehicle_capacity_kg
        decimal vehicle_age_years
    }
```

## Tables

| Table | Grain | Rows | Key | Built from |
|---|---|---|---|---|
| `Fact_Shipment` | One road shipment | 2,580 | `shipment_id` | `Stg_Shipments` |
| `Dim_Date` | One calendar day | 1,827 | `Date` | Generated in Power Query from the min / max shipment date (full years) |
| `Dim_Carrier` | One carrier | 30 | `carrier_id` | Distinct carriers from `Stg_Shipments` |
| `Dim_Vehicle` | One vehicle | 274 | `vehicle_id` | Distinct vehicles from `Stg_Shipments` |

`Stg_Shipments` is a staging query that is **not loaded** to the model. It holds the cleaning steps once, and every table references it.

## Relationships

| From (many) | To (one) | Cardinality | Filter direction |
|---|---|---|---|
| `Fact_Shipment[shipment_date]` | `Dim_Date[Date]` | Many-to-one | Single |
| `Fact_Shipment[carrier_id]` | `Dim_Carrier[carrier_id]` | Many-to-one | Single |
| `Fact_Shipment[vehicle_id]` | `Dim_Vehicle[vehicle_id]` | Many-to-one | Single |

## Design decisions

| Decision | Reason |
|---|---|
| Separate `Dim_Carrier` and `Dim_Vehicle` from one flat file | Attributes that are constant per carrier and per vehicle are stored once. Slicers then filter through one clean relationship. |
| `carrier_tier` stays in the fact table | The same carrier has different tiers on different shipments (9 of 30 carriers), so tier describes the contract for that shipment, not the carrier. |
| No vehicle-carrier relationship | 272 of 274 vehicles are used by more than one carrier, so the fleet is shared. Both dimensions link only to the fact. |
| Low-cardinality descriptors (service level, shipment type, pricing type, status) stay in the fact | Each has 5-8 values and no extra attributes, so a separate dimension adds joins without adding information. |
| `Dim_Date` marked as date table, full calendar years | Gives a continuous calendar for month and quarter trends and correct sorting (`Month` sorted by `Month Number`, `Year-Quarter` by `Year-Quarter Key`). |
| `Season` column (Peak Nov-Dec / Regular Jan-Oct) | Supports the peak-season finding as a slicer without hard-coding months in DAX. |
| Signed `cost_variance_usd` recalculated | The raw variance column is an absolute value and does not reconcile (see [data quality](data_quality.md)). |
| `discourageImplicitMeasures` enabled | Visuals must use the documented measures, so every number on the report has one definition. |
| `DataFolder` parameter | The CSV path is set in one place, which keeps the project reproducible on any machine. |

## Validation built into the queries

- `Fact_Shipment`, `Dim_Carrier` and `Dim_Vehicle` stop the refresh with an error if their key is not unique. A duplicate key cannot silently break a relationship.
- Row counts and totals are reconciled against Excel. See [data_quality.md § Reconciliation](data_quality.md#5-reconciliation).
