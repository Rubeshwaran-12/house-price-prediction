# House Price Prediction — Supervised Machine Learning (Week 3 Project)

## Project Description
This project builds an end-to-end supervised machine learning pipeline to predict house
prices from features like area, bedrooms, bathrooms, location, and amenities. It was
completed as the Week 3 assignment for the Machine Learning Internship Program.

## Dataset Used
`house_price_dataset.csv` — 607 rows, 14 columns (13 input features + `price` target).
Features include area (sq ft), bedrooms, bathrooms, stories, age, garage spaces, distance
to city center, a location desirability score, and amenities (main road access, furnishing
status, air conditioning, guest room, basement).

- **Problem type:** Regression (target `price` is continuous)
- **Rows after cleaning:** 600 (7 duplicates removed)

## Technologies Used
- Python 3
- Pandas, NumPy
- Scikit-learn (train_test_split, StandardScaler, LinearRegression, metrics)
- Matplotlib, Seaborn (visualizations)
- Jupyter Notebook

## Project Workflow
1. **Data understanding** — inspected shape, feature types, and target variable
2. **Preprocessing** — handled missing values (median imputation), removed duplicates,
   encoded categorical variables (binary mapping + one-hot encoding), standardized
   numeric features
3. **Train/test split** — 80% train / 20% test
4. **Model training** — Linear Regression
5. **Prediction** — generated predictions on the test set
6. **Evaluation** — MAE, MSE, RMSE, R² Score

## Results

| Metric | Value |
|---|---|
| MAE | 58,146.88 |
| MSE | 8,349,526,883.93 |
| RMSE | 91,375.75 |
| R² Score | 0.9285 |

The model explains ~93% of the variance in house prices, with area, furnishing status,
air conditioning, and location score as the strongest predictors.

## Steps to Run the Project
```bash
# 1. Clone the repository
git clone <your-repo-url>
cd house-price-prediction

# 2. Install dependencies
pip install pandas numpy scikit-learn matplotlib seaborn jupyter

# 3. Launch the notebook
jupyter notebook House_Price_Prediction.ipynb
```

## Repository Contents
- `House_Price_Prediction.ipynb` — full notebook with code, comments, and outputs
- `house_price_dataset.csv` — dataset used
- `House_Price_Prediction_Report.docx` — project report
- `README.md` — this file

## Author
Machine Learning Internship — Week 3 Assignment

#MachineLearning #Python #ScikitLearn #DataScience #DakhEduSolutions
