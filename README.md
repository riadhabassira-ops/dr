
# Glasgow Recycling Facilities Optimization — MS361 Case Study (2023)

**Course:** MS361 Understanding & Optimizing Business Systems  
**Type:** Individual assignment  
**Problem:** Optimal selection of recycling facilities to minimize cost while meeting capacity and sustainability constraints.

## TL;DR
- **Model 1:** Existing facilities only → Total cost £7,185.25 → 160 units unprocessed.
- **Model 2:** Existing + new facilities (E, F) → Total cost £6,465.25 → All waste processed.
- **Recommendation:** Open facilities E & F for cost savings & future capacity.

## Problem Setup
- 10 city zones; each has waste collection demand (kg).  
- 4 existing facilities (A–D); 2 candidate facilities (E, F) at £75k fixed cost each.  
- Costs include recycling per zone–facility + disposal cost for unprocessed waste (£16.25/kg).  
- Capacity limits per facility.

## Data
- **Input:** Demand by zone, recycling cost matrix, facility capacities.  
- **Output:** Optimal assignment of zones to facilities + cost decomposition.

## Models
1. **Model 1:** Restrict to existing facilities only.  
2. **Model 2:** Allow opening E & F (fixed cost added).  

Both solved via linear optimization (Excel Solver).

## Results
| Model         | Total Cost (£) | Facilities Used    | Waste Unprocessed (kg) |
|---------------|---------------|--------------------|-------------------------|
| Model 1        | 7,185.25       | A–D                | 160                     |
| Model 2        | 6,465.25       | A–D + E + F         | 0                       |

Model 2 dominates despite initial £75k cost → long-run savings & full waste coverage.

## Recommendation (Plain English)
- Open E & F to eliminate unprocessed waste & reduce costs long-term.
- Future-proofs Glasgow waste system for population growth.

## Project Structure
```
.
├── README.md
├── data/               # input dataset (synthetic/public version only)
├── model/              # Excel model sheets (Model 1 & Model 2)
├── report/             # summary letter in plain English
└── figures/            # optional cost plots or assignments
```



## Acknowledgements
MS361 brief; Glasgow waste management optimization case.
