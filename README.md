# ML-Project-2nd-Year
# MPG Prediction Using Linear Regression (Auto MPG Dataset)

This repository contains my **2nd-year Machine Learning course project**: building a regression model to predict a car’s fuel efficiency (MPG) using the classic **Auto MPG** dataset. The project walks through data loading, cleaning, feature engineering, visualization, and training a **Linear Regression** model in Python. :contentReference[oaicite:0]{index=0}  

---

##  Project Overview

The goal of this project is to:

- Predict **miles per gallon (mpg)** for cars using their technical specifications.
- Explore how features like **horsepower, weight, cylinders, displacement, model year, origin, and car name** affect MPG.
- Practice a full ML workflow as part of a **university ML course project**.

Main steps implemented:

1. **Data Loading**
   - Read the raw `auto-mpg.data` file using `pandas.read_csv` with custom column names.
2. **Exploratory Data Analysis (EDA)**
   - Inspect data with `head()`, `info()`, and `describe()`.
3. **Data Cleaning**
   - Handle invalid `horsepower` values marked as `'?'` by removing those rows.
   - Convert `horsepower` from `object` to numeric (`float`).
4. **Feature Engineering**
   - Separate features `X` and target `y` (`mpg`).
   - Label encode the categorical `car_name` column using `LabelEncoder` from `sklearn`.
5. **Train–Test Split**
   - Split the data into training and testing sets using `train_test_split` (80% / 20%).
6. **Visualization**
   - 3D scatter plot of:
     - X-axis: `horsepower`
     - Y-axis: `weight`
     - Z-axis: `displacement`
     - Color: `mpg`
   - Visualizes how power and weight relate to fuel efficiency.
7. **Model Training & Evaluation**
   - Train a **Linear Regression** model on the processed data.
   - Evaluate using standard regression metrics (e.g., MAE, RMSE, R²).  
   > 📌 You can update this README with your actual metric values once computed.

---

## 🧾 Dataset

The project uses the **Auto MPG** dataset (originally from the UCI Machine Learning Repository).  
The dataset columns are:

- `mpg` – miles per gallon (target)
- `cylinders` – number of cylinders
- `displacement` – engine displacement
- `horsepower` – engine horsepower (cleaned and converted to float)
- `weight` – vehicle weight
- `acceleration` – acceleration time
- `model_year` – model year
- `origin` – origin code (1: USA, 2: Europe, 3: Japan)
- `car_name` – car model name (label encoded for modeling)

---

## Tech Stack

- **Language:** Python
- **Libraries:**
  - `pandas`
  - `numpy`
  - `scikit-learn`
  - `matplotlib` (including `mpl_toolkits.mplot3d` for 3D plots)

---


