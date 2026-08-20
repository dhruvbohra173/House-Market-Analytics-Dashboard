# 🏡 House Price Predictor

An end-to-end **Machine Learning project** that predicts Bangalore residential property prices using real-world housing data and regression-based machine learning techniques.

## 📌 Project Overview

The goal of this project is to build a reliable machine learning pipeline for predicting house prices based on property characteristics such as:

* Location
* Total area
* Number of bedrooms
* Number of bathrooms
* Property type
* Other engineered numerical features

The dataset contains **13K+ property records**.

## 🛠️ Tech Stack

* **Python**
* **NumPy**
* **Pandas**
* **Scikit-learn**
* **Matplotlib**
* **Seaborn**
* **Jupyter Notebook**

## 🔄 Machine Learning Pipeline

```text
Raw Dataset
     ↓
Data Cleaning
     ↓
Exploratory Data Analysis
     ↓
Feature Engineering
     ↓
Data Transformation
     ↓
Train/Test Split
     ↓
Model Training
     ↓
Model Evaluation
     ↓
Price Prediction
```

## 🧹 Data Preprocessing

Several preprocessing techniques were implemented to improve the quality of the dataset.

### Area Standardization

Real-estate listings contained multiple area measurement formats.

The project implements custom transformations to standardize **5+ different area measurement units** into consistent numerical features.

### Handling Range-Based Values

Some property attributes were provided as ranges rather than single numerical values.

These values were processed and transformed into usable numerical features for machine learning.

### Data Cleaning

The preprocessing pipeline handles:

* Missing values
* Inconsistent values
* Duplicate records
* Outliers
* Irregular categorical values
* Incorrect numerical formats

## 📊 Exploratory Data Analysis

EDA was performed to understand relationships within the dataset.

Key techniques include:

* Correlation analysis
* Distribution analysis
* Outlier detection
* Feature relationships
* Price vs. area analysis
* Location-based analysis

Example questions explored:

* How does property size affect price?
* Which features have the strongest relationship with price?
* How do prices vary across locations?
* Are there significant outliers in property prices?

## 🤖 Machine Learning

The project uses **Linear Regression** as the primary prediction model.

The workflow includes:

1. Preparing the feature matrix.
2. Splitting data into training and testing sets.
3. Training the regression model.
4. Generating predictions.
5. Evaluating model performance.

## 📈 Model Evaluation

The model can be evaluated using standard regression metrics such as:

* **R² Score**
* **Mean Absolute Error (MAE)**
* **Mean Squared Error (MSE)**
* **Root Mean Squared Error (RMSE)**

These metrics help evaluate how accurately the model predicts property prices.

## 📂 Project Structure

```text
House-Price-Predictor/
│
├── data/
│   └── Bengaluru_House_Data.csv
│
├── notebooks/
│   └── house_price_prediction.ipynb
│
├── model/
│   └── model.pkl
│
├── src/
│   └── preprocessing.py
│
└── README.md
```

## 🚀 How to Run

### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd House-Price-Predictor
```

### 2. Install Dependencies

```bash
pip install numpy pandas scikit-learn matplotlib seaborn jupyter
```

### 3. Run the Notebook

```bash
jupyter notebook
```

Open the project notebook and run the cells sequentially.

## 🎯 Skills Demonstrated

* Python Programming
* Data Cleaning
* Data Preprocessing
* Feature Engineering
* Exploratory Data Analysis
* Statistical Analysis
* Regression
* Machine Learning
* Data Visualization
* Model Evaluation

## 📌 Project Highlights

| Metric                  |             Value |
| ----------------------- | ----------------: |
| Property Records        |              13K+ |
| Area Units Standardized |                5+ |
| Primary Model           | Linear Regression |
| ML Pipeline             |        End-to-End |
| Domain                  |       Real Estate |

## 🔮 Future Improvements

* Compare multiple models such as Random Forest and XGBoost.
* Perform hyperparameter tuning.
* Add location-based feature engineering.
* Deploy the model using **Streamlit**.
* Build an interactive web interface for real-time predictions.

## 👨‍💻 Author

**Dhruv**
B.Tech Mining Engineering — IIT (ISM) Dhanbad

Interested in **Data Analytics, Machine Learning & Quantitative Finance**.
