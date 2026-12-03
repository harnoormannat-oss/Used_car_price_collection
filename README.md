# Used Car Price Prediction

CMP6202 Artificial Intelligence and Machine Learning Project

This project compares two supervised regression models for estimating advertised used-car prices:
- Linear Regression (baseline)
- Random Forest Regressor (non-linear ensemble)

## Important dataset note

The supplied `used_cars.csv` is **not the UK AutoTrader dataset described in the draft report**. Its columns include `brand`, `model`, `model_year`, `milage`, `fuel_type`, `engine`, `transmission`, `ext_col`, `int_col`, `accident`, `clean_title`, and `price`. The prices are recorded with a **US dollar ($) symbol**, and mileage is presented in miles. Do not describe these results as a UK-market model unless you replace this file with the intended UK dataset and rerun the analysis.

The notebook models the original dollar-denominated target. It does not silently convert prices or claim that currency conversion makes the data representative of the UK market.

## Project files

- `used_car_price_prediction.ipynb` — full analysis, data cleaning, exploratory charts, train/test split, model training, evaluation, and feature importance.
- `data/used_cars.csv` — supplied CSV file. Check the dataset's original licence/redistribution permissions before making this file public. If redistribution is not allowed, remove this file from the repository and update the notebook's data path and README to link to the original source.
- `requirements.txt` — Python packages required.
- `.gitignore` — excludes common temporary and environment files.

## Run the project

1. Install Python 3.10 or newer.
2. Create and activate a virtual environment (optional but recommended).
3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Launch Jupyter:

   ```bash
   jupyter notebook
   ```

5. Open `used_car_price_prediction.ipynb` and choose **Run All**.

The notebook uses `random_state=42` for reproducibility. Model scores may vary if you change the dataset or preprocessing.

## Method

- Remove duplicate rows and rows without a usable target price.
- Parse price strings such as `$10,300` into numeric values.
- Parse mileage strings such as `51,000 mi.` into numeric values.
- Derive vehicle age from `model_year` using a fixed reference year (2026).
- Exclude the target and high-cardinality model text from the predictors to keep the initial experiment manageable; predictors used are the available structured vehicle attributes.
- Split data into 80% training and 20% test data.
- Use scikit-learn pipelines so imputation, scaling, and one-hot encoding are fitted within the training data.
- Compare MAE, RMSE, and R² on training and held-out test data.
- Use five-fold cross-validation on the training set and report permutation feature importance for the final model.

## Limitations

This is an educational baseline, not a professional vehicle valuation tool. The CSV appears to represent US-market listings, and advertised prices are not necessarily final sale prices. Missing vehicle details, selection bias, unusual listings, and market changes can affect predictions. Confirm the source and licence of the dataset before public redistribution.
