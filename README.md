# SWYNEX Data Preparation & Exploratory Data Analysis

Covers **Task 1 (Data Preparation)** and **Task 2 (Exploratory Data Analysis)** for the **SWYNEX Technologies** internship using `smart_logistics_dataset.csv` (1,000 rows × 16 columns, 0 duplicates, `2024-01-01` to `2024-12-30`)[span_0](start_span)[span_0](end_span)[span_1](start_span)[span_1](end_span)[span_2](start_span)[span_2](end_span)[span_3](start_span)[span_3](end_span)[span_4](start_span)[span_4](end_span).

## Repository Structure
- `data_preparation.ipynb` — Task 1 audit, `datetime64[ns]` parsing, whitespace cleanup, and `category` optimization (memory cut from `125.1+ KB` to `105.1+ KB`).
- `Task_2_EDA.ipynb` — Task 2 distributions, correlations, temporal/asset breakdowns, and coordinate checks[span_5](start_span)[span_5](end_span)[span_6](start_span)[span_6](end_span)[span_7](start_span)[span_7](end_span)[span_8](start_span)[span_8](end_span).

## Data Preparation & Missingness Decision
- **Audit & types:** 15 of 16 columns had 0 nulls; `Asset_ID` (10 trucks) stayed `object` while `Shipment_Status`, `Logistics_Delay_Reason`, and `Traffic_Status` were cast to `category`.
- **`Logistics_Delay_Reason` (263 nulls / 26.3%):** Kept as `'Not Recorded'` rather than dropping rows to preserve sample size and sensor/timestamp context during EDA, while flagging limits on root-cause attribution.

## Coordinate & Spatiotemporal Check
- **Global bounds:** `Latitude` (`-89.7915` to `89.8701`) and `Longitude` (`-179.8202` to `179.9237`) span full global ranges[span_9](start_span)[span_9](end_span)[span_10](start_span)[span_10](end_span)[span_11](start_span)[span_11](end_span).
- **Findings:** Scatter plots across beginning, middle, and end of month show uniform global spread with no corridors[span_12](start_span)[span_12](end_span), and lat/lon × time heatmaps show isolated spikes (up to ~68–70%) without neighboring-band consistency[span_13](start_span)[span_13](end_span)[span_14](start_span)[span_14](end_span)—pointing to synthetic/noisy geography rather than routing bottlenecks.

## Key EDA Findings
- **Target balance:** 566 delayed (56.6%) vs. 434 not delayed (43.4%).
- **Traffic association:** Heavy traffic had a 100% delay rate vs. 35.06% (Clear) and 35.94% (Detour)—a strong signal/leakage check, not proof of causation.
- **Numeric correlations:** Near zero against `Logistics_Delay` (`Waiting_Time` strongest at ~`-0.063`), with small mean/median gaps.
- **Assets & time:** `Truck_10` peaked at 64.76% (`Truck_5` lowest at 49.46%), June at 66.23% (September 48.19%), Tuesdays at 65%, and 17:00 at 69.44%, with no clear workload link or multi-year seasonality[span_15](start_span)[span_15](end_span).

## How to Run
1. Clone or download the repo with `smart_logistics_dataset.csv` in the same folder.
2. Open `data_preparation.ipynb` and `Task_2_EDA.ipynb` in Google Colab or Jupyter (`pandas`, `numpy`)[span_16](start_span)[span_16](end_span)[span_17](start_span)[span_17](end_span)[span_18](start_span)[span_18](end_span).
3. Run all cells sequentially from top to bottom.
