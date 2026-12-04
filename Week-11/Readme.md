# Week 11 – Automobile Data Cleaning and Preprocessing

## Project Description
This project focuses on cleaning, preprocessing, and analyzing automobile data using Python. It includes handling missing values, converting data types, feature engineering, removing duplicate records, and performing group-based analysis.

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
- Car Make
- Fuel Type
- Body Style
- Engine Location
- Horsepower
- Engine Size
- Curb Weight
- City MPG
- Highway MPG
- Price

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

### 3. Data Exploration
- Displayed the first five and last five records.
- Checked dataset shape.
- Displayed column names.
- Checked dataset information.
- Generated statistical summaries.
- Identified categorical and numerical columns.

### 4. Handle Missing Values
- Replaced `?` values with NaN.
- Identified missing values.
- Calculated missing-value percentages.
- Identified columns with more than 20% missing values.
- Converted selected columns into numeric data types.

### 5. Data Cleaning
Handled missing values in the following columns:
- Horsepower
- Peak RPM
- Bore
- Stroke
- Price

Filled missing values using:
- Make-wise median values.
- Overall median values for remaining missing values.

### 6. Data Type Conversion
Converted columns into appropriate data types:
- Horsepower to integer.
- Peak RPM to float.
- Price to float.
- Bore to float.
- Stroke to float.

### 7. Feature Engineering
Created two new features:

**Power-to-Weight Ratio**

Calculated using:

`(horsepower / curb-weight) × 1000`

**Combined MPG**

Calculated using:

`(city-mpg + highway-mpg) / 2`

### 8. Automobile Analysis

**Body Style Analysis**

Grouped automobile data by body style and calculated the average:
- Horsepower
- Engine Size
- Curb Weight
- Price
- Combined MPG

**Engine Location Analysis**

Grouped automobile data by engine location and calculated the average:
- Horsepower
- Engine Size
- Curb Weight
- Price

### 9. Final Data Validation
- Checked final dataset information.
- Checked remaining missing values.
- Identified duplicate records.
- Removed duplicate records.
- Checked the final dataset shape.

### 10. Save Cleaned Dataset
Saved the final processed dataset as:

`automobile_cleaned.csv`

## How to Run the Project

1. Install Python or open Google Colab.
2. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn
```

3. Upload the `Automobile_data.csv` dataset.
4. Open `Week11.ipynb`.
5. Run all cells.
6. Download the generated `automobile_cleaned.csv` file.

## Output
The project generates a cleaned automobile dataset named `automobile_cleaned.csv`, containing processed data and newly engineered features.

## Conclusion
This project demonstrates automobile data cleaning, preprocessing, feature engineering, and group-based analysis using Python. It helps prepare automobile data for further analysis by handling missing values, correcting data types, creating useful features, and removing duplicate records.
