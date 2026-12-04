# Week 9 – House Sales Data Cleaning and Preprocessing

## Project Description
This project focuses on cleaning and preprocessing house sales data using Python. It includes handling missing values, removing duplicate records, feature engineering, calculating price per square foot, and detecting outliers using statistical methods.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Dataset
**Dataset Name:** `kc_house_data.csv`

The dataset contains house sales information such as:
- Price
- Bedrooms
- Bathrooms
- Living Area
- Lot Area
- Year Built
- Renovation Year
- Sale Date

## Project Steps

### 1. Import Libraries
Imported the required Python libraries:
- Pandas for data manipulation.
- NumPy for numerical operations.
- Matplotlib for data visualization.
- Seaborn for statistical visualization.

### 2. Load Dataset
Loaded the house sales dataset using Pandas `read_csv()` function.

### 3. Data Cleaning
- Removed duplicate records.
- Replaced zero values in bedrooms and bathrooms with NaN.
- Filled missing values using median values.
- Checked missing values in the dataset.

### 4. Date and Feature Engineering
- Converted the date column into datetime format.
- Extracted the sale year.
- Calculated house age.
- Calculated renovation age.

### 5. Feature Creation
Created two new features:
- `price_per_sqft_living` – Price divided by living area.
- `price_per_sqft_lot` – Price divided by lot area.

### 6. Outlier Detection
- Created a box plot to visualize house price outliers.
- Calculated Q1 and Q3.
- Calculated Interquartile Range (IQR).
- Identified outliers using the IQR method.

### 7. Save Cleaned Dataset
Saved the processed dataset as:

`cleaned_house_sales.csv`

## How to Run the Project

1. Install Python.
2. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn
```

3. Download the dataset `kc
