# California-Housing-Price-Analysis
An analysis of California housing prices, exploring geographic patterns, affordability, and key drivers of home value for UCI Datathon 2026.

# A Data-Driven Framework Using 1990 California Housing Data
### A Data-Driven Framework for Identifying Housing Crisis Zones
**UCI Datathon 2026 — Heist: Unlock the Data**  
**Omni Data Challenge: Best Application of Omni Data Visualization**

---

## Research Question
Given limited policy resources, which California communities 
should be prioritized for housing intervention?

---

## Dataset
**California Housing Dataset** (20,640 records, 1990 U.S. Census)  
**Visualization Tool:** Omni Data Platform  
**Live Dashboard:** [insert Omni share link]

---

## Framework Overview

Rather than simply describing housing prices, this project builds a 
data-driven prioritization framework in three steps:

1. Define housing crisis zones using an Affordability Index
2. Compare how crisis burden varies across geographic categories
3. Prioritize crisis zones by combined socioeconomic stress

---

## Engineered Features

| Feature | Formula / Rule | Purpose |
|---|---|---|
| Affordability Index | Median House Value / (Median Income × 10,000) | Proxy for housing purchase burden |
| Crisis Flag | Affordability Index ≥ 5 → Crisis Zone | Binary indicator of severe housing stress |
| Overcrowding Index | Population / Households | Proxy for household crowding pressure |
| Priority Tier | Crisis status combined with income and overcrowding thresholds | Ranking intervention urgency |

### Priority Tier Logic
- **High Priority**: Crisis Zone + below-average income + above-average overcrowding
- **Medium Priority**: Crisis Zone + one additional stress factor
- **Lower Priority Crisis**: Crisis Zone only
- **Non-Crisis**: Affordability Index < 5

*Income and overcrowding thresholds are based on dataset-wide averages 
(Median Income avg: 3.87, Overcrowding Index avg: 2.90).*

---
## Exploratory Motivation

Before defining crisis zones, I first explored the spatial distribution of housing values across California. This initial map suggested a strong coastal concentration of high housing values, motivating a more policy-oriented question: where should intervention be prioritized when resources are limited?

![Geographical Distribution of Housing Values](images/Geographical_distribution.png)

## Dashboard & Key Findings

### Figure 1. Housing Crisis Zones Across California
Crisis zones (red) are heavily concentrated along the Bay Area and 
coastal Southern California, while inland and northern regions 
remain largely affordable (green).

![Housing Crisis Zone Map](images/crisis_zone_map.png)

---

### Figure 2. Crisis Share by Ocean Proximity
NEAR BAY and NEAR OCEAN communities have the highest crisis zone 
proportions (65–70%), while INLAND has the lowest (~20%). Coastal 
proximity is strongly associated with housing unaffordability.

![Crisis Zone Share](images/crisis_share_by_region.png)

---

### Figure 3. Stress Within Crisis Zones
Crisis zone residents cluster in the low-income, high-overcrowding 
quadrant (Median Income < 2.5), indicating that unaffordability 
co-occurs with broader socioeconomic stress.

![Crisis Stress](images/stress_crisis.png)

---

### Figure 3b. Stress Outside Crisis Zones
Non-crisis residents spread across higher income levels (up to 3.5+) 
with lower overcrowding, confirming a clear structural divide between 
crisis and non-crisis communities.

![Non-Crisis Stress](images/stress_non_crisis.png)

---

### Figure 4. Priority Zones for Housing Intervention
High Priority zones (red) concentrate in the Bay Area and Los Angeles. 
Medium Priority zones (orange) extend along the broader coastal 
corridor. These communities face the greatest combined burden of 
unaffordability, low income, and overcrowding.

![Priority Map](images/priority_map.png)

---

## Policy Takeaway
- Crisis zones are geographically concentrated, not randomly distributed
- Coastal communities bear disproportionate affordability pressure 
  relative to inland regions
- Priority intervention should focus on areas where unaffordability 
  overlaps with lower income and higher overcrowding
- The Bay Area and coastal Los Angeles emerge as the most urgent 
  targets under this framework

---

## Conclusion
This analysis identifies that housing crisis zones in 1990s California 
were systematically concentrated in coastal communities where high 
housing costs coincided with lower incomes and higher overcrowding. 
Although this dataset reflects 1990 conditions, it provides a useful 
historical baseline for understanding how housing stress was spatially 
structured across California.

---

## Data Limitations
- Dataset reflects 1990 Census data and does not represent 
  current conditions
- Median House Value is capped at $500,001, causing 
  underestimation of high-end prices
- ISLAND category contains only 5 records and is excluded 
  from primary conclusions

---

## Team
- Xinyu Zhang
- Yilin Shen
- Yining Wei
