# Week 12 – Automobile Data Analysis and Market Positioning

## Project Description
This project focuses on automobile data analysis, data visualization, performance comparison, fuel efficiency, and market positioning using Python. It uses different visualization techniques to understand the relationship between automobile features, pricing, engine performance, and fuel consumption.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab

## Dataset
**Dataset Name:** `Automobile_data.csv`

The dataset contains automobile information such as:
- Car Manufacturer
- Fuel Type
- Engine Type
- Horsepower
- Engine Size
- Curb Weight
- Body Style
- City MPG
- Highway MPG
- Vehicle Price

## Project Steps

### 1. Import Libraries
Imported the required Python libraries:
- Pandas for data manipulation.
- NumPy for numerical operations.
- Matplotlib for data visualization.
- Seaborn for statistical visualization.

### 2. Load Dataset
- Uploaded the automobile dataset.
- Loaded the CSV file using Pandas.
- Displayed the first five records.
- Checked dataset shape and information.
- Identified missing values.

### 3. Data Preparation
- Standardized column names.
- Converted selected columns into numeric data types.
- Created the `combined_mpg` feature.
- Created the `power_to_weight_ratio` feature.

### 4. Data Visualization

Created different visualizations to analyze automobile performance and pricing.

**Horsepower vs Automobile Price**
- Used a scatter plot.
- Compared horsepower and vehicle price based on fuel type.

**Engine Size vs City MPG**
- Used a scatter plot.
- Analyzed the relationship between engine size and fuel efficiency.

**Price Distribution Across Body Styles**
- Used a box plot.
- Compared automobile prices across different body styles.

**Average Price by Fuel Type and Engine Type**
- Used a bar plot.
- Compared average prices based on fuel type and engine type.

**Automobile Correlation Heatmap**
- Used a correlation matrix and heatmap.
- Identified relationships between numerical automobile features.

### 5. Brand Analysis
Grouped automobile data by manufacturer and calculated:
- Average Price
- Average Horsepower
- Average Combined MPG

Sorted automobile brands based on average price and created a bar chart.

### 6. Performance vs Fuel Efficiency
Created a scatter plot to analyze:
- Horsepower
- Combined MPG
- Curb Weight
- Fuel Type

This visualization helps understand the relationship between vehicle performance and fuel efficiency.

### 7. Automobile Market Positioning Report
Generated a summary report containing:
- Total number of vehicles.
- Total number of columns.
- Average vehicle price.
- Average horsepower.
- Average combined MPG.
- Most expensive automobile brand.
- Most affordable automobile brand.

## How to Run the Project

1. Install Python or open Google Colab.
2. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn
```

3. Upload the `Automobile_data.csv` dataset.
4. Open `Week_12.ipynb`.
5. Run all cells.
6. View the generated charts and automobile market positioning report.

## Output
The project generates:
- Automobile performance visualizations.
- Fuel efficiency analysis.
- Price comparison charts.
- Correlation heatmap.
- Brand-wise price analysis.
- Automobile market positioning report.

## Conclusion
This project demonstrates automobile data analysis and visualization using Python. It helps understand automobile pricing, engine performance, fuel efficiency, manufacturer comparisons, and market positioning through statistical analysis and graphical representations.
