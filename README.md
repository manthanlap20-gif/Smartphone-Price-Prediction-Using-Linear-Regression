# Smartphone-Price-Prediction-Using-Linear-Regression
Build a Machine Learning model that predicts the price of a smartphone based on its specifications.
# 📱 Smartphone Price Prediction Using Linear Regression

A Machine Learning project that predicts the **selling price of smartphones** based on their specifications using **Linear Regression**.

The project follows a complete Machine Learning workflow, including **Data Understanding, Exploratory Data Analysis (EDA), Data Cleaning, Feature Engineering, Data Preprocessing, Model Training, Prediction, Evaluation, and Model Interpretation**.

---

## 📌 Project Overview

Smartphone prices vary depending on specifications such as RAM, internal storage, battery capacity, camera specifications, refresh rate, operating system, brand, and 5G support.

The objective of this project is to build a Linear Regression model that learns the relationship between smartphone specifications and their selling prices and uses that relationship to predict prices for unseen smartphones.

---

## 🎯 Objective

* Predict smartphone prices using Machine Learning.
* Analyze which smartphone specifications influence price.
* Perform Exploratory Data Analysis on smartphone data.
* Clean and preprocess the dataset.
* Train a Linear Regression model.
* Evaluate model performance using multiple regression metrics.
* Interpret model coefficients to understand feature influence.

---

## 📊 Dataset

The dataset contains:

* **980 smartphone records**
* **12 columns**
* Target variable: **`price`**

### Dataset Features

| Feature                | Description                |
| ---------------------- | -------------------------- |
| `brand_name`           | Smartphone brand           |
| `model`                | Smartphone model name      |
| `price`                | Selling price — Target     |
| `rating`               | Smartphone rating          |
| `has_5g`               | 5G availability            |
| `battery_capacity`     | Battery capacity           |
| `ram_capacity`         | RAM capacity               |
| `internal_memory`      | Internal storage           |
| `refresh_rate`         | Display refresh rate       |
| `os`                   | Operating system           |
| `primary_camera_rear`  | Rear camera specification  |
| `primary_camera_front` | Front camera specification |

The project data includes categorical and numerical variables, with some missing values in fields such as rating, battery capacity, operating system, and front-camera specifications.

---

## 🔍 Exploratory Data Analysis

Several EDA techniques were used to understand the dataset and relationships between smartphone specifications and price.

### Analysis Performed

* Dataset structure and data types
* Summary statistics
* Missing-value analysis
* Duplicate-value checking
* Univariate analysis
* Bivariate analysis
* Correlation analysis
* Distribution analysis
* Outlier detection
* Brand-wise price analysis
* RAM vs Price analysis
* Actual vs Predicted Price visualization

### Important Correlation Findings

The correlation analysis showed:

| Feature          | Correlation with Price |
| ---------------- | ---------------------: |
| Internal Memory  |              **0.557** |
| RAM Capacity     |              **0.386** |
| Rating           |              **0.284** |
| Refresh Rate     |              **0.244** |
| Battery Capacity |             **-0.159** |

## `Internal Memory` had the strongest positive numerical relationship with smartphone price, followed by `RAM Capacity`.

## 🧹 Data Cleaning & Feature Engineering

The dataset was prepared before model training.

### Steps Included

* Removed duplicate records.
* Removed records where the target `price` was missing.
* Identified missing values in relevant features.
* Checked numerical distributions.
* Used IQR-based analysis for detecting price outliers.
* Prepared numerical and categorical features for Machine Learning.

The project specifically uses duplicate removal, target-value validation, and IQR-based processing during data cleaning.

---

## ⚙️ Data Preprocessing

The project uses Scikit-learn preprocessing techniques to prepare the dataset for Linear Regression.

The workflow includes:

* Train-test splitting
* Numerical feature preprocessing
* Categorical feature preprocessing
* Missing-value imputation
* Feature transformation
* `ColumnTransformer`
* `Pipeline`

These preprocessing components are implemented using Scikit-learn.

---

## 🤖 Machine Learning Model

### Algorithm Used

**Linear Regression**

Linear Regression is used to learn the relationship between smartphone specifications and selling price.

The model learns coefficients for the processed features. These coefficients help explain how different features contribute to the predicted smartphone price.

### Why Linear Regression?

* Simple and interpretable.
* Suitable for regression problems.
* Provides feature coefficients.
* Easy to evaluate using standard regression metrics.
* Useful as a baseline regression model.

---

## 📈 Model Evaluation

The trained model is evaluated using four regression metrics:

### 1. MAE — Mean Absolute Error

Measures the average absolute difference between actual and predicted prices.

### 2. MSE — Mean Squared Error

Measures the average squared prediction error.

### 3. RMSE — Root Mean Squared Error

Represents the square root of MSE and expresses the error in the same unit as the target.

### 4. R² Score

Measures how well the model explains the variation in smartphone prices.

The project calculates **MAE, MSE, RMSE, and R² Score** on the test data.

---

## 📊 Model Interpretation

Feature coefficients were analyzed to understand which processed features have the greatest influence on predictions.

The project:

* Calculates coefficients for processed features.
* Sorts features using their absolute coefficient values.
* Displays the **Top 20 influential features**.
* Visualizes the **Top 10 influential features** using a horizontal bar chart.
* Uses coefficient signs to interpret whether a feature contributes toward higher or lower predicted prices.

---

## 📱 Key Insights

Some important findings from the analysis include:

* Higher internal storage is strongly associated with higher smartphone prices.
* RAM has a positive relationship with smartphone price.
* Premium brands generally have higher prices.
* Better rear-camera specifications are generally associated with higher prices.
* Higher refresh-rate smartphones are commonly found in premium segments.
* 5G-enabled smartphones tend to have higher prices.
* Brand is an important factor when predicting smartphone price.

The dataset also contains **549 5G smartphones and 431 non-5G smartphones**.

---

## 📉 Visualizations

The project includes several visualizations, including:

* 📊 Distribution plots
* 📦 Box plots
* 🔵 Scatter plots
* 🔥 Correlation heatmap
* 📈 Actual vs Predicted Price plot
* 📊 Feature coefficient bar chart
* 📱 Brand-wise price analysis

The Actual vs Predicted Price plot compares test-set prices with model predictions; points closer to the perfect-prediction line indicate smaller prediction errors.

---

## 🛠️ Technologies Used

### Programming Language

* Python

### Libraries

* **Pandas** — Data manipulation and analysis
* **NumPy** — Numerical computation
* **Matplotlib** — Data visualization
* **Seaborn** — Statistical visualization
* **Scikit-learn** — Machine Learning and preprocessing

### Environment

* Google Colab / Jupyter Notebook

---

## 🔄 Machine Learning Workflow

```text
Dataset
   ↓
Data Understanding
   ↓
Exploratory Data Analysis
   ↓
Data Cleaning
   ↓
Feature Engineering
   ↓
Data Preprocessing
   ↓
Train-Test Split
   ↓
Linear Regression
   ↓
Model Training
   ↓
Price Prediction
   ↓
Model Evaluation
   ↓
Feature Interpretation
   ↓
Business Insights
```

---

## 📁 Project Structure

```text
Smartphone-Price-Prediction/
│
├── Smartphone Price Prediction Using Linear Regression.ipynb
├── dataset/
│   └── smartphone_data.csv
│
├── images/
│   ├── correlation_heatmap.png
│   ├── price_distribution.png
│   ├── actual_vs_predicted.png
│   └── feature_coefficients.png
│
└── README.md
```

> Update the filenames above according to the actual files you upload to your GitHub repository.

---

## 🚀 How to Run the Project

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/Smartphone-Price-Prediction.git
```

### 2. Open the Notebook

Open:

```text
Smartphone Price Prediction Using Linear Regression.ipynb
```

using **Google Colab** or **Jupyter Notebook**.

### 3. Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

### 4. Run the Notebook

Run the cells sequentially from:

```text
Data Loading
      ↓
EDA
      ↓
Data Cleaning
      ↓
Preprocessing
      ↓
Model Training
      ↓
Prediction
      ↓
Evaluation
      ↓
Interpretation
```

---

## 💡 Business Value

This project demonstrates how Machine Learning can be used to support **data-driven smartphone pricing decisions**.

The analysis can help:

* Manufacturers understand pricing factors.
* Retailers estimate smartphone selling prices.
* Businesses compare product specifications.
* Analysts identify important pricing features.
* Customers understand how specifications can affect smartphone prices.

The original project concludes that the model provides a foundation for smartphone price estimation and data-driven decision-making.

---

## 🔮 Future Scope

The project can be improved further by:

* Comparing Linear Regression with **Random Forest Regressor**.
* Experimenting with **XGBoost** and other advanced regression algorithms.
* Performing hyperparameter tuning.
* Using additional smartphone specifications.
* Creating a web application for real-time price prediction.
* Deploying the trained model using an API.
* Adding automated model retraining with new smartphone data.

---

## 👨‍💻 Author

**Manthan Rokade**

**Computer Engineering**

---

## ⭐ Project Highlights

```text
📱 Smartphone Price Prediction
🤖 Linear Regression
📊 Exploratory Data Analysis
🧹 Data Cleaning
⚙️ Feature Engineering
🔄 Data Preprocessing
📈 Model Evaluation
🔍 Feature Interpretation
💼 Business Insights
```

---

## 📜 License

This project is created for **educational and learning purposes**.

