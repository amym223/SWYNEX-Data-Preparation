# SWYNEX-Data-Preparation
#Task 1: Supply chain & logistics Data Preparation

## Overview
This repository contains the data cleaning for 1 000 rows and 16 columns of logistics and asset tracking dataset spanning calendar year '2024-01-01' to '2024-12-30'.
The goal is to validate the the data quality and check for duplicates and standardize the data types and document the key data assumptions prior to Exploratory Data analysis (EDA).

## Repository Structure
'data_preparation.ipynb' containing data inspection, type conversions and validation checks.

## Data preparation steps
1. **Completeness  & Range Validation:** Verified that all 16 columns contained 1 000 non-null records.
3. **Datetime Parsing:** Converted 'Timestamp" from string ('object') to 'datetime64[ns]' for chronological ordering and time-based feature extraction.
4. **Categorical Standardization:** Audited unique values and converted low-cardinality text columns ('Shipment_Status', 'Traffic_Status', and 'Logistics_Delay_Reason') to 'category' dtype.
5. **Identifier & Numeric Verification:** Retained 'Asset_ID' as a text identifier and confirmed numeric types ('int64'/'float64') across operational, environmental, and user metrics.

## Document Assumptions
- *Temporal scope:* All tmestamps fall within 2024 ('2024-01-01 to '2024-12-30') and are recordede in the same timezone
- *Binary logistics_Delay indicator* 'Logistics_Delay' contains only '0' and '1' (mean '0.566') and contains only ')' and '1' ('0' = No Delay, '1' = Delayed)
- *Nan Delay Reasons:* The 236 NaN 'Logistics_Delay_Reason' were replaced with "Not Recorded' as the delay reason might not have been one of the 3 valid categories for selection when reporting

## How to Run
1. Clone this Repository
2. Ensure 'pandas' is installed ('pip install pandas').
3. Open and run 'data_preparation.ipynb' in Jupyter Notebook, Google colab or VS Code
