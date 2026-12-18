
# OM 620 – Python Data Analysis and Inventory Optimization

## Project Overview

This repository contains Group 3's combined analysis from Assignments 1 and 2 for OM 620. The objective of this project is to calculate safety stock using historical inventory transaction data.

We used Python to clean and transform the data, evaluate demand variability, and calculate safety stock at 75%, 90%, and 95% service levels.

## Analysis Steps

### Step 1 – Standardize the Transaction Data

We reviewed the metadata and standardized the column names in the transaction dataset to ensure consistency throughout the analysis.

### Step 2 – Identify and Address Unusual Values

We used descriptive statistics to identify negative order quantities, negative unit prices, zero quantities, and unusually high lead times. We investigated these values to determine how they could affect safety stock calculations.

### Step 3 – Handle Missing Values

We examined missing values across each column and determined how to handle them based on their relevance to the analysis. Particular attention was given to SKU numbers, inventory types, and stocking types.

### Step 4 – Extract Manufacturing Countries

We created a country column using the manufacturing site codes to support geographic analysis of inventory transactions.

### Step 5 – Explore Finished Goods Inventory

We filtered the initial dataset to finished goods (FG) with a make-to-stock (MTS) designation. This identified:

- 375 unique SKUs
- 19 known manufacturing sites
- 54 known divisions

We also examined the highest and lowest transactions by order quantity and total sales value.

### Step 6 – Aggregate Data by SKU

Using the findings from the data preparation phase, we moved toward calculating safety stock.

We reloaded the original dataset, applied an alternative cleaning approach, and filtered for make-to-stock transactions. We then aggregated order quantity by SKU using minimum, maximum, mean, median, variance, and standard deviation, along with average lead time.

This resulted in 497 aggregated groups, including an Unknown SKU category. Unlike the initial exploration, this phase was not restricted to finished goods.

### Step 7 – Calculate Safety Stock

We evaluated demand variability using the coefficient of variation and variance-to-mean ratio to guide our selection of probability distributions.

We calculated safety stock at 75%, 90%, and 95% service levels using normal and negative binomial distributions.

### Step 8 – Evaluate Safety Stock Results

We compared the calculated safety stock quantities at the 95% service level to identify the SKUs with the highest and lowest safety stock requirements, along with the average safety stock across the aggregated groups.

### Step 9 – Compare Alternative Methods

We calculated safety stock using an empirical quantile approach and compared its results with the normal and negative binomial methods.

## Key Findings

At the 95% service level, we obtained the following average safety stock quantities:

| Calculation Method | Average Safety Stock |
| --- | ---: |
| Normal Distribution | 120.00 units |
| Negative Binomial Distribution | 123.67 units |
| Selected Distribution | 123.15 units |
| Empirical Quantile | 113.98 units |

Using the selected distribution method:

- SKU AC3ADABF had the highest safety stock at 370 units.
- SKU 58F77D5E had the lowest safety stock at 30 units.

## Conclusion

This project demonstrates how data cleaning, statistical analysis, and inventory management concepts can be combined to calculate safety stock.

Our findings show that the selection of a calculation method affects inventory requirements. Before implementing these results, the organization should validate the data cleaning assumptions, inventory filtering criteria, and actual service-level performance.

## Repository Structure

- `data/`: Original transaction data, metadata, and assignment image.
- `notebooks/Assignments_1_and_2.ipynb`: Combined Python analysis.

[View the Combined Notebook](notebooks/Assignments_1_and_2.ipynb)

## Tools

Python, Jupyter Notebook, pandas, NumPy, SciPy, and plotnine.

To run the notebook, open it from the `notebooks` directory with the required Python packages installed. The calculation phase reloads the source data and applies its own cleaning methodology.

## Group Members

Fernando Green, Tyler Hensel, Jacob Ramer, and Elise Wallace.
