
# House Sales Data Analysis 📊

## Overview

This project performs exploratory data analysis and preprocessing on the **House Sales** dataset. It examines house prices, property characteristics, sale dates, construction years, and renovation details. It handles missing entries and invalid zero values in room counts, derives house age and renovation age metrics, calculates price per square foot for living and lot areas, and exports the cleaned dataset for further analysis or modelling.

## Dataset 📁

**File:** `kc_house_data.csv`

| Column | Description |
|---|---|
| `id` | Unique identifier of the house |
| `date` | Date on which the house was sold |
| `price` | Sale price of the house |
| `bedrooms` | Number of bedrooms |
| `bathrooms` | Number of bathrooms |
| `sqft_living` | Interior living area in square feet |
| `sqft_lot` | Total land area in square feet |
| `floors` | Number of floors |
| `waterfront` | Indicates whether the property has a waterfront view |
| `view` | Rating of the property's view |
| `condition` | Overall condition of the house |
| `grade` | Overall construction and design grade |
| `sqft_above` | Square footage excluding the basement |
| `sqft_basement` | Square footage of the basement |
| `yr_built` | Year the house was constructed |
| `yr_renovated` | Year the house was renovated |
| `zipcode` | ZIP code of the property |
| `lat` | Latitude of the property |
| `long` | Longitude of the property |
| `sqft_living15` | Average living area of the nearest 15 houses |
| `sqft_lot15` | Average lot area of the nearest 15 houses |

## Objectives 🎯

1. Understand the structure and quality of the house sales dataset.
2. Identify and handle missing values.
3. Handle invalid zero values in bedroom and bathroom counts.
4. Convert sale dates into proper datetime format.
5. Calculate house age based on construction year.
6. Calculate renovation age and renovation status.
7. Derive price per square foot for living area and lot area.
8. Perform exploratory data analysis using visualizations.
9. Export the cleaned dataset.

## Methodology ⚙️

### 1. Data Inspection
- Preview the first five records.
- Check dataset dimensions and column names.
- Examine data types using `df.info()`.
- Generate summary statistics using `df.describe()`.
- Check missing values and duplicate records.

### 2. Data Cleaning
- Identify missing entries in all columns.
- Fill missing numerical values using the median, where applicable.
- Handle invalid zero values in `bedrooms` and `bathrooms` by replacing them with the median.
- Check and remove duplicate records, if present.

### 3. Date Parsing
The `date` column is converted into pandas datetime format to enable date-based analysis.

- Extract the sale year from the date column.
- Create a new feature called `sale_year`.

### 4. Feature Engineering

The following derived features are created:

- **House Age:** Calculate the age of the house using sale year minus construction year.
- **Renovation Age:** Calculate the number of years since renovation.
- **Renovation Status:** Identify whether a house has been renovated.
- **Price per Living Sqft:** Calculate house price divided by living area.
- **Price per Lot Sqft:** Calculate house price divided by lot area.

### 5. Data Visualization

The following visualizations are used to understand the dataset:

- **House Price Distribution:** Histogram to examine the distribution of house prices.
- **House Age vs House Price:** Scatter plot to understand the relationship between house age and sale price.

### 6. Export
The processed dataset is saved as `cleaned_house_sales_data.csv`.

## Requirements 📦

- Python 3.8 or later
- pandas
- NumPy
- Matplotlib
- Seaborn

Install the dependencies with:

```bash
pip install pandas numpy matplotlib seaborn
```

## Usage ▶️

1. Open Google Colab.
2. Upload `kc_house_data.csv`.
3. Run the notebook cells sequentially.
4. Perform data cleaning and feature engineering.
5. Generate visualizations.
6. Download the cleaned dataset as `cleaned_house_sales_data.csv`.

## Project Structure

```text
.
├── kc_house_data.csv
├── cleaned_house_sales_data.csv
├── Week_9_House_Sales_Analysis.ipynb
└── README.md
```

## Output

The cleaned dataset contains all original columns along with the following additional features:

- `sale_year`
- `house_age`
- `renovation_age`
- `is_renovated`
- `price_per_sqft_living`
- `price_per_sqft_lot`
