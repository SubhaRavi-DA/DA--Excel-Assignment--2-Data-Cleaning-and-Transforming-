# DA--Excel-Assignment--2-Data-Cleaning-and-Transforming-
# Data Cleaning & Formatting Workflow

This document outlines the step-by-step data cleaning, transformation, and formatting procedures applied to the product dataset.

## 1. Handling Missing Values
* **Price:** Used the `SUMIF` function referencing the **Product Name** column to calculate and populate missing price entries.
* **Category:** Applied `IF` and `XLOOKUP` functions to retrieve and fill missing category text values.
* **Manual Entry:** Manually populated out-of-context missing records with the `Outdoor` category.

## 2. Correcting Inconsistent Data
* **Product Name:** Applied the `PROPER` function to standardize text formatting into consistent title/sentence case.
* **Category:** Used an `IF` function to identify and correct spelling errors (e.g., standardizing `"Electronics"`).

## 3. Removing Duplicates
* **Entire Range:** Selected the full dataset range, navigated to **Data > Remove Duplicates**, and selected all columns/fields to remove exact duplicate rows.

## 4. Splitting and Merging Data
* **Product ID (Splitting):** Used `RIGHT`, `LEFT`, and `LEN` functions to extract the **Manufacture Date** and **Product Code** from the `Product ID` string.
* **Product Name (Merging):** Used the `CONCAT` function to combine two separate cells into a single unified field.

## 5. Number Formatting
* **Price:** Updated the column data type to **Currency** format.
* **Manufacturing Date:** Updated the column data type to **Date** format.

## 6. Conditional Formatting
* **Price (Color/Scale Bar):** Applied conditional formatting using a **Scale Bar** to visually highlight price magnitudes.
* **Category / Price (Rule-Based):** Created a custom rule under **Conditional Formatting > Manage Rules** to highlight specific price values based on category conditions.
Here is the raw Markdown code if you also want to copy and paste it directly:

Markdown
# Data Cleaning & Formatting Workflow

This document outlines the step-by-step data cleaning, transformation, and formatting procedures applied to the product dataset.

## 1. Handling Missing Values
* **Price:** Used the `SUMIF` function referencing the **Product Name** column to calculate and populate missing price entries.
* **Category:** Applied `IF` and `XLOOKUP` functions to retrieve and fill missing category text values.
* **Manual Entry:** Manually populated out-of-context missing records with the `Outdoor` category.

## 2. Correcting Inconsistent Data
* **Product Name:** Applied the `PROPER` function to standardize text formatting into consistent title/sentence case.
* **Category:** Used an `IF` function to identify and correct spelling errors (e.g., standardizing `"Electronics"`).

## 3. Removing Duplicates
* **Entire Range:** Selected the full dataset range, navigated to **Data > Remove Duplicates**, and selected all columns/fields to remove exact duplicate rows.

## 4. Splitting and Merging Data
* **Product ID (Splitting):** Used `RIGHT`, `LEFT`, and `LEN` functions to extract the **Manufacture Date** and **Product Code** from the `Product ID` string.
* **Product Name (Merging):** Used the `CONCAT` function to combine two separate cells into a single unified field.

## 5. Number Formatting
* **Price:** Updated the column data type to **Currency** format.
* **Manufacturing Date:** Updated the column data type to **Date** format.

## 6. Conditional Formatting
* **Price (Color/Scale Bar):** Applied conditional formatting using a **Scale Bar** to visually highlight price magnitudes.
* **Category / Price (Rule-Based):** Created a custom rule under **Conditional Formatting > Manage Rules** to highlight specific price values based on category conditions.
```[cite: 1]
