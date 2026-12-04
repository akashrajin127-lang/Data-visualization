# Week 10 – House Sales Data Analysis and Visualization

## Project Description
This project focuses on analyzing house sales data using Python. It explores the relationship between house prices and different property features through data visualization, statistical analysis, and feature engineering.

## Technologies Used
- Python
- Pandas
- Matplotlib
- Seaborn
- Google Colab

## Dataset
**Dataset Name:** `kc_house_data.csv`

The dataset contains house sales information, including:
- House Price
- Living Area
- Grade
- Condition
- Waterfront
- Latitude and Longitude
- Year Built
- Renovation Year

## Project Steps

### 1. Import Libraries
Imported the required Python libraries:
- Pandas for data manipulation.
- Matplotlib for data visualization.
- Seaborn for statistical visualization.

### 2. Load Dataset
Loaded the house sales dataset using Pandas `read_csv()` function.

### 3. Data Exploration
- Displayed the first five rows.
- Checked dataset information using `info()`.

### 4. Data Visualization

Created different visualizations to understand house prices:

- **Living Area vs House Price:** Used a regression plot to analyze the relationship between living area and price.
- **House Price by Grade:** Used a box plot to compare prices across house grades.
- **House Price by Condition:** Analyzed house prices based on property condition.
- **Waterfront vs Non-Waterfront Prices:** Compared prices of waterfront and non-waterfront properties.
- **Geographic House Prices:** Used latitude and longitude to visualize house prices geographically.

### 5. Feature Engineering
Created new features:
- `sale_year` – Extracted the year from the sale date.
- `property_age` – Calculated property age using sale year and construction year.
- `is_renovated` – Identified whether a house has been renovated.
- `price_per_sqft_living` – Calculated price per square foot of living area.

### 6. Statistical Analysis
Calculated average house prices based on:
- Waterfront status.
- House grade.
- House condition.

Also calculated average price per square foot for each house grade.

### 7. Output
Generated visualizations and statistical results to understand the factors affecting house prices.

## How to Run the Project

1. Install Python or open Google Colab.
2. Install the required libraries:

```bash
pip install pandas matplotlib seaborn
```

3. Upload `kc_house_data.csv`.
4. Open `Week10.ipynb`.
5. Run all cells.
6. View the generated charts and statistical results.

## Conclusion
This project demonstrates house sales data analysis using Python. It uses different visualization techniques and statistical methods to understand how living area, grade, condition, waterfront status, location, and property age relate to house prices.
