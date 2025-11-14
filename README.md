# Sybrin-Systems

# House Prices EDA & Feature Analysis

## Project Overview
This project performs exploratory data analysis (EDA) on the **Ames Housing dataset** to understand the key factors that influence house prices. The goal is to identify the most important features, handle missing data, explore distributions, and prepare insights for future predictive modeling.

## Dataset
- **Source:** [Kaggle - House Prices: Advanced Regression Techniques](https://www.kaggle.com/c/house-prices-advanced-regression-techniques/data)  
- **Target Variable:** `SalePrice` — the property's sale price in dollars.  
- **Features:** Includes numeric, categorical, and ordinal variables such as `OverallQual`, `GrLivArea`, `GarageCars`, `YearBuilt`, `Neighborhood`, `ExterQual`, etc.

## Notebook Structure
1. **Data Understanding**
   - Overview of dataset structure, numerical and categorical features, missing values, and duplicates.
2. **Data Cleaning & Preparation**
   - Handling missing values, encoding categorical and ordinal variables, and ensuring consistent data types.
3. **Exploratory Data Analysis (EDA)**
   - Descriptive statistics (mean, median, mode, variance)
   - Visualizations: histograms, scatterplots, heatmaps
   - Correlation analysis to identify key features
4. **Key Features & Insights**
   - Top features correlated with SalePrice:  
     `OverallQual`, `TotalSF`, `GrLivArea`, `GarageCars`, `GarageArea`, `TotalBsmtSF`, `1stFlrSF`, `FullBath`, `TotRmsAbvGrd`, `YearBuilt`, `YearRemodAdd`, `MasVnrArea`, `Fireplaces`, `GarageYrBlt`
   - Patterns, outliers, and potential issues observed.
5. **Recommendations for Future Modeling**
   - Feature transformations (log-transform skewed features)
   - Outlier handling (cap or remove extreme values)
   - Encoding strategies for high-cardinality categorical variables
   - Creation of new features (e.g., TotalSF, house age, remodeled age)
   - Modeling considerations: tree-based models (Random Forest, XGBoost), linear regression with normalization

## Key Findings
- **Strong Influencers:** Overall quality, total square footage, living area, and garage features are highly correlated with SalePrice.
- **Neighborhood Matters:** Location significantly impacts house price.
- **Age of House:** Newer or recently remodeled houses tend to sell for more.
- **Patterns:** Numeric features like GrLivArea and LotArea are right-skewed; categorical features like Neighborhood show clear price stratification.
- **Data Issues:** Columns such as PoolQC, Alley, and FireplaceQu have many missing values; skewed variables may need log transformation.

## Tools & Libraries
- Python 3.12.4  
- Pandas, NumPy — data manipulation  
- Matplotlib, Seaborn — data visualization  
- Scikit-learn — feature selection and encoding  
- Jupyter Notebook — analysis and presentation  

## How to Run
1. Clone the repository or download the notebook.  
2. Place the Ames Housing dataset CSV files (`train.csv` and `test.csv`) in the same folder as the notebook.  
3. Open the notebook in Jupyter or any compatible IDE.  
4. Run all cells from top to bottom — the notebook is organized to execute without errors.

## Future Work
- Apply machine learning models to predict SalePrice using the identified key features.  
- Explore advanced feature engineering and interaction terms.  
- Test different encoding techniques for high-cardinality categorical variables.  
- Implement outlier treatment and log transformations to improve model performance.
