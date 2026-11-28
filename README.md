# OM 620 – Python Data Analysis and Inventory Optimization

## Project Overview
This repository contains Group 3's Assignments 1 and 2 for OM 620. The project uses Python to prepare transactional inventory data and calculate safety stock for finished goods (FG) with a made-to-stock (MTS) stocking type.

## Assignment 1 – Data Cleaning
- Standardized column names using the metadata.
- Examined missing values, unusual order quantities, unit prices, and lead-time outliers.
- Prepared transaction data for SKU-level inventory analysis.

## Assignment 2 – Safety Stock Analysis
- Aggregated demand statistics and average lead time by SKU.
- Calculated safety stock at 75%, 90%, and 95% service levels using normal and negative binomial distributions.
- Compared results with a non-parametric quantile approach.

## Key Findings
At the 95% service level, the combined normal and negative binomial approach produced an average safety stock of approximately 123 units. SKU AC3ADABF had the largest safety stock and SKU 58F77D5E had the smallest under this approach. The normal-only approach averaged approximately 120 units, while the negative-binomial-only approach averaged approximately 124 units.

## Repository Structure
- `data/`: Original transaction data, metadata, and assignment image.
- `notebooks/Assignments_1_and_2.ipynb`: Combined assignment notebook.

## Tools
Python, Jupyter Notebook, pandas, NumPy, SciPy, and plotnine.

To run the notebook, open it from the `notebooks` directory with the required Python packages installed. Assignment 2 reloads the source data and uses its own cleaning methodology.

## Group Members
Fernando Green, Tyler Hensel, Jacob Ramer, and Elise Wallace.
