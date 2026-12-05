# Business Insights & Recommendations

Scope: 2,580 road-fleet shipments, 2020-2024 (simulated business data). Each finding follows **Business question → Analysis → Evidence → Insight → Implication → Recommendation**. The findings describe patterns in the data. They show where performance gaps sit, not proof of what causes them.

**Baseline:** on-time rate 84.8% (5.2 pt below the 90% target). Actual freight cost $7.43M vs $6.90M planned (+$528K, +7.7%).

---

## 1. Executive Overview: when does performance slip?

**Business question:** Is the road fleet meeting its on-time and budget targets, and when does performance slip?

**Analysis:** On-time rate and cost variance % by calendar month (all years combined), checked against the quarterly trend to confirm the pattern repeats each year.

**Evidence**

| Period | Share of shipments | On-time rate | Cost vs plan | Share of total overrun |
|---|---|---|---|---|
| Jan-Oct | 83.7% | 86.8% | +3.4% | 37.8% |
| **Nov-Dec** | **16.3%** | **74.8%** | **+30.5%** | **62.2%** |

- November (76.0%) and December (73.8%) are the only months below 80% on time. Every other month is between 83.5% and 88.5%.
- November and December run 30.0% and 31.0% over plan. Every other month is below 10%.
- The Q4 cost spike appears in all five years (Q4 variance +15% to +25% vs +1% to +12% in Q1-Q3).
- Pricing mix in Nov-Dec is similar to the rest of the year (dynamic pricing 9.5% vs 10.3%, spot carriers 20.7% vs 22.0%). Even without dynamic-pricing shipments, Nov-Dec still runs 27.9% over plan.

**Insight:** November-December is the weak point every year. Service falls by 12 points and cost runs 30% over plan, so two months create 62% of the annual overrun. The pricing and carrier mix barely changes, so the gap points to a plan that is not built for peak-season rates and capacity.

**Implication:** The budget baseline understates peak-season cost, so the overrun looks like a surprise every year, and service drops when demand is highest.

**Recommendation**
1. Start peak-season planning in Q3: secure contracted capacity and rates for November-December before October ends.
2. Set a separate Nov-Dec cost baseline, so cost variance is tracked against a realistic plan and real overspend stays visible.
3. Track Nov-Dec on-time rate weekly with the `Season` slicer, using a recovery trigger below 80%.

---

## 2. Delivery Performance: who drives late deliveries?

**Business question:** Which carriers drive late deliveries, and where should delivery performance be fixed first?

**Analysis:** On-time rate by carrier tier, share of volume vs share of late shipments, quarterly trend by tier group, and a carrier scorecard.

**Evidence**

| Carrier tier | On-time rate |
|---|---|
| Contracted | 91.1% |
| Tier 1 Preferred | 90.1% |
| Tier 2 Approved | 84.3% |
| Spot Market | 73.1% |
| Tier 3 Spot | 70.5% |

| Tier group | Share of shipments | Share of late shipments | On-time rate |
|---|---|---|---|
| Contracted / Approved | 78.2% | 58.9% | 88.6% |
| **Spot** | **21.8%** | **41.1%** | **71.4%** |

- The gap holds in both regular and peak months: spot 73.3% vs contracted / approved 90.6% in Jan-Oct, and 60.9% vs 78.4% in Nov-Dec.
- Six carriers are below 76% on time: CAR-020 (67.7%), CAR-008 (71.3%), CAR-009 (72.4%), CAR-004 (74.7%), CAR-027 (75.0%), CAR-003 (75.3%).
- Late deliveries average 3.0 days past the promised date.

**Insight:** Spot carriers handle about one in five shipments but almost half of the late deliveries. Their on-time rate is 17 points lower than contracted / approved carriers, and the gap holds all year.

**Implication:** Every 100 shipments moved from contracted to spot carriers adds about 17 late deliveries (28.6% vs 11.4% late).

**Recommendation**
1. Move time-critical service levels (expedited, overnight, cold chain) to contracted or Tier 1 carriers, and keep spot capacity for economy loads.
2. Review the six carriers below 76% in a monthly scorecard. Agree a recovery plan, or shift volume to carriers above 90%.
3. Measure progress with `Spot Share of Late Shipments` (current 41.1%).

---

## 3. Cost & Operational Efficiency: where does the overrun come from?

**Business question:** Where does the cost overrun come from, and how efficiently is the fleet loaded?

**Analysis:** Cost variance % and share of overrun by pricing type, and weight utilization and load-factor mix by shipment type and vehicle type.

**Evidence: cost**

| Pricing type | Share of shipments | Cost vs plan | Share of total overrun |
|---|---|---|---|
| **Dynamic Pricing** | **10.2%** | **+23.6%** | **31.6%** |
| Contract | 59.6% | +6.1% | 47.2% |
| Spot | 24.5% | +5.2% | 15.8% |
| Tender Award | 5.3% | +4.3% | 3.7% |
| Spot Market | 0.4% | +68.7% | 1.7% |

Every dynamic-pricing shipment ran over plan (median +20% per shipment). All other pricing types combined ran +5.8%.

**Evidence: fleet loading**

| Shipment type | Avg weight utilization |
|---|---|
| **Full Truckload** | **52.9%** |
| Less Than Truckload | 64.3% |
| Parcel | 64.1% |
| Last Mile Courier | 64.8% |
| Same Day | 60.9% |

- 171 of 837 FTL trips (20.4%) are classed as empty runs (0-5% load). They cost $293K in freight.
- Across the whole road fleet, the empty-run rate is 9.7% and average weight utilization is 60.4%.

**Insight:** One in ten shipments, the dynamic-pricing ones, creates almost a third of the overrun. At the same time, full-truckload trips, which are paid as a full truck, carry on average just over half a load, and one in five runs nearly empty.

**Implication:** Dynamic pricing adds cost that the plan never budgets for. Empty and half-loaded FTL trips are paid capacity that carries no revenue.

**Recommendation**
1. Convert recurring dynamic-pricing lanes to contract rates, or agree a price cap, so these shipments stay within the planned cost band.
2. Introduce backhaul matching for FTL return trips to cut empty runs.
3. Consolidate FTL loads below 50% utilization (290 trips) into fuller loads or LTL.
4. Track `Empty Run Rate` and FTL `Avg Weight Utilization` monthly on the Cost & Efficiency page.

---

## Priority summary

| Priority | Action | KPI to track | Current |
|---|---|---|---|
| 1 | Peak-season capacity and budget plan (Nov-Dec) | Cost Variance % (Nov-Dec), On-Time Rate (Nov-Dec) | +30.5% / 74.8% |
| 2 | Shift time-critical volume from spot to contracted carriers | Spot Share of Late Shipments | 41.1% |
| 3 | Contract or cap dynamic-pricing lanes | Cost Variance % (Dynamic Pricing) | +23.6% |
| 4 | Backhaul matching and FTL load consolidation | Empty Run Rate (FTL), Avg Weight Utilization (FTL) | 20.4% / 52.9% |

## Limitations

- Synthetic dataset: the findings show the analysis method on a simulated case, not results from a real operator.
- The 90% on-time target is a business assumption.
- Associations are not causes. For example, the data shows that spot carriers are late more often, but it does not show why.
- Freight cost only. Accessorial, fuel surcharge and detention charges are not part of the planned-vs-actual comparison.
