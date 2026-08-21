# NYC Airbnb Listings Analysis

## Business Problem
Since 2008, Airbnb has let hosts list directly to travelers, bypassing traditional hotels. Unlike hotels with standardized pricing tiers, individual hosts often lack the market data to price competitively — overpricing leads to low occupancy, underpricing loses revenue. This project answers three questions:
- **For hosts:** What location, room type, and availability factors most strongly influence nightly pricing across NYC's boroughs?
- **For guests:** How do price and quality (reviews) vary by neighborhood, to help find the best value?
- **For the platform:** Which boroughs and host types drive the most booking activity, and why?

## Dataset
**Source:** [New York City Airbnb Open Data](https://www.kaggle.com/datasets/dgomonov/new-york-city-airbnb-open-data) (Kaggle, public) — Airbnb's 2019 NYC listing activity
**Size:** 48,895 listings (rows) × 16 attributes (columns), no duplicate records, all 5 NYC boroughs

| Category | Variables | Purpose |
|---|---|---|
| Location | neighbourhood_group, neighbourhood, latitude, longitude | Borough/neighborhood identification, geospatial mapping |
| Listing Type | room_type | Entire home/apt, Private room, Shared room |
| Pricing | price, minimum_nights | Nightly cost, minimum stay requirement |
| Popularity | number_of_reviews, reviews_per_month, last_review | Demand and guest engagement |
| Host Info | host_id, host_name, calculated_host_listings_count | Host identity and portfolio size |
| Availability | availability_365 | Days per year the listing is bookable |

## 1. Data Cleaning (Python / Pandas)
- Imputed missing `host_name` values by mapping `host_id` → the host's first known name; remaining nulls set to "Unknown"
- Filled missing `name` values with "Unknown"
- Filled missing `reviews_per_month` with 0 (no reviews yet)
- Converted `last_review` to proper datetime type
- Converted `id` and `host_id` to string type (correct handling as dimensions, not measures, in Power BI/Tableau)
- Removed hidden newline/carriage-return characters from `name` and `host_name` (was breaking CSV parsing)
- Result: **48,895 rows fully cleaned**, zero missing values except `last_review` (10,052 nulls — legitimately never-reviewed listings)

## 2. Exploratory Data Analysis & Statistics
- Computed mean, median, mode, std deviation, and variance for all key numeric fields (e.g., mean price $141.31 vs. median $105 — highlighting strong right-skew from luxury outliers)
- Built a full correlation matrix: pricing shows **weak correlation** with all numeric features (strongest: longitude at -0.26), confirming price is driven by categorical factors (location, room type) rather than numeric behavior; `number_of_reviews` and `reviews_per_month` are strongly correlated (0.59), as expected
- Grouped analysis: price by borough, price by room type, and a borough × room type pivot table

**Price by borough (mean):** Manhattan $178.9 · Brooklyn $117.9 · Staten Island $98.6 · Queens $95.0 · Bronx $85.4
**Price by room type (mean):** Entire home/apt $194.6 · Private room $84.8 · Shared room $67.7

## 3. Data Modeling (Star Schema)
Restructured the flat table into a star schema for efficient, scalable Power BI analysis:
- `fact_listing` — central fact table holding measurable data per listing
- `dim_host`, `dim_neighborhood` — descriptive dimension tables
- Improves dashboard performance, avoids redundant data, and speeds up filtering by location/host

## 4. Dashboard (Power BI)
Built on the star-schema model across 4 pages:
- **Overview** — KPI cards: total listings, total hosts, median price, average availability
- **Price** — price trends, distribution by range, breakdowns by borough and room type
- **Popularity** — review activity by borough, room type, and top-reviewed neighborhoods
- **Availability** — availability patterns by borough, room type, and host portfolio size

## Key Insights
1. **Location and room type drive price, not booking behavior.** Manhattan averages $179/night vs. $85 in the Bronx (2x); entire homes average $195 vs. $68 for shared rooms (~3x). Numeric factors (reviews, availability) correlate weakly with price (r < 0.26) — pricing is a categorical decision.
2. **Minimum-stay length is the strongest driver of guest engagement.** 1-night-minimum listings average 1.61 reviews/month — nearly 5x higher than 30+-night listings (0.32/month); used by 26% of all listings.
3. **A meaningful share of "Airbnb" supply behaves like commercial rental inventory.** Hosts with 20+ listings keep units available ~279 days/year vs. ~78 for single-listing hosts (3.5x); ~1 in 10 listings comes from a host with 6+ properties.
4. **High-demand boroughs show real supply saturation.** 36% of listings show zero current availability, concentrated in Brooklyn (39%) and Manhattan (38%), vs. 11% in Staten Island.

## Recommendations
- **Hosts:** shorter minimum-stay requirements meaningfully increase review velocity — a low-cost lever hosts fully control
- **Pricing strategy:** benchmark by borough × room type together, not a single city-wide average
- **Market analysts/policy:** distinguish single-listing hosts from multi-property operators — they behave differently
- **Demand planning:** factor in the ~38% zero-availability rate when estimating real Manhattan/Brooklyn capacity

## Limitations
Static 2019 snapshot (no year-over-year price history); ~20% of listings have no reviews, likely understating engagement for newer listings; findings are correlational, not causal.

## Repository Structure
\`\`\`
├── README.md
├── notebooks/
│   ├── 1_data_cleaning.ipynb
│   └── 2_eda_statistics.ipynb
├── dashboard.pbix
└── images/
    └── (dashboard page screenshots)
\`\`\`

## Tools
Python (Pandas) · Power BI (Star Schema, DAX)