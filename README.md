# SWYNEX-Data-Preparation
#Task 1: Supply chain & logistics Data Preparation

## Dataset Overview
- ​File: smart_logistics_dataset.csv
- ​Shape: 1,000 rows × 16 columns
- ​Date Range (Timestamp): 2024-01-01 to 2024-12-30
​- Memory Footprint: Reduced from 125.1+ KB to 105.1+ KB after type optimization.

## Repository Structure
'data_preparation.ipynb' containing data inspection, type conversions and validation checks.

## Data preparation & Cleaning Steps
- ​Data Import & Initial Audit
​Loaded smart_logistics_dataset.csv with pandas and inspected shape, column names, df.info(), and df.isnull().sum().

​Confirmed 15 of 16 columns had zero missing values; Logistics_Delay_Reason had 263 missing values (737 non-null).

- ​Missing Value Handling
​Inspected unique values in Logistics_Delay_Reason (nan, 'Weather', 'Traffic', 'Mechanical Failure').

​Replaced missing values with 'Not Recorded' using .fillna('Not Recorded') to preserve all 1,000 rows for downstream analysis.

​Added a non-mutating verification check (pd.crosstab with .fillna("MISSING")) to inspect delay reasons against Logistics_Delay and Shipment_Status, alongside a duplicate-row check (df.duplicated().sum()).

## Key Assumptions & Limitations
​- Logistics_Delay_Reason missingness: Missing values are assumed to reflect unrecorded delay reasons (or selections outside the listed options) and are labeled 'Not Recorded'. Cross-tabulation against Logistics_Delay and Shipment_Status should be reviewed during EDA to confirm whether missingness correlates with non-delayed shipments.

​Schema consistency: Asset_ID (10 unique truck IDs) remains object in the current notebook and can be cast to category alongside the other categorical columns during future iterations.

​Coordinate bounds: Latitude (-89.7915 to 89.8701) and Longitude (-179.8202 to 179.9237) span full global bounds; route realism should be validated before geospatial analysis or modeling.

## ​Data Type Optimization & Validation
- ​Parsed Timestamp and verified zero unparseable values before assigning datetime64[ns].
- ​Stripped whitespace and converted Shipment_Status, Logistics_Delay_Reason, and Traffic_Status from object to category, lowering DataFrame memory usage from 125.1+ KB to 105.1+ KB.
- ​Numeric & Categorical Sanity Checks
​Generated summary statistics (min, 50%, max, mean) across numeric and datetime fields.
- ​Verified unique sorted categories for Logistics_Delay_Reason, Shipment_Status, and Traffic_Status.
​

## How to Run
1. ​Clone this repository or download the files into a single working directory.
2. ​Ensure Python with numpy and pandas is installed (or open data_preparation.ipynb in Google Colab / Jupyter).
3. ​Place smart_logistics_dataset.csv in the same directory as data_preparation.ipynb.
4. ​Run all cells sequentially from top to bottom.

###This file is accompanied by a LinkedIn Demo Post
