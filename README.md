# 📈 Simple Linear Regression

A practical implementation of **Simple Linear Regression** using Python and Scikit-learn to understand the relationship between **Years of Experience** and **Salary**.

This project focuses on understanding the complete machine learning workflow — from loading the dataset and splitting the data to training, prediction, and visualization.

## 📌 Project Overview

Simple Linear Regression models the relationship between one independent variable and one dependent variable using a straight-line equation:

**Y = β₀ + β₁X + ε**

Where:

* `Y` → Dependent variable
* `X` → Independent variable
* `β₀` → Intercept
* `β₁` → Slope
* `ε` → Error term

In this project:

* **Independent Variable:** Years of Experience
* **Dependent Variable:** Salary

The objective is to train a model that learns the relationship between experience and salary and predicts salaries for unseen data.

## 📂 Project Structure

```text
SimpleLinearRegression/
│
├── Salary_Data.csv
└── simple_linear_regression.py
```

## 🔄 Machine Learning Workflow

```text
Dataset
   ↓
Data Preprocessing
   ↓
Train-Test Split
   ↓
Model Training
   ↓
Prediction
   ↓
Visualization
```

## 📊 Dataset

The dataset contains information about:

| Feature           | Description                                |
| ----------------- | ------------------------------------------ |
| `YearsExperience` | Number of years of professional experience |
| `Salary`          | Corresponding salary                       |

The dataset is divided into:

* **80% Training Data**
* **20% Testing Data**

```python
X_train, X_test, y_train, y_test = train_test_split(
    X, y, train_size=0.8, random_state=0
)
```

## 🧠 Model Training

The project uses Scikit-learn's `LinearRegression` model:

```python
regressor = LinearRegression()
regressor.fit(X_train, y_train)
```

After training, the model predicts salary values for the test dataset:

```python
y_pred = regressor.predict(X_test)
```

## 📈 Visualization

The project generates two visualizations:

### Training Set

The training data points are plotted along with the regression line learned by the model.

* 🔴 Red points → Actual observations
* 🔵 Blue line → Regression line

### Test Set

The trained regression line is plotted against the test data to visualize how well the model generalizes to unseen observations.

## 🛠️ Technologies Used

* **Python**
* **NumPy**
* **Pandas**
* **Matplotlib**
* **Scikit-learn**

## ⚙️ Installation

Clone the repository:

```bash
git clone <your-repository-url>
cd <your-repository-name>
```

Install the required libraries:

```bash
pip install numpy pandas matplotlib scikit-learn
```

Run the project:

```bash
python simple_linear_regression.py
```

## 💡 Key Learnings

Through this project, I gained a practical understanding of:

* Simple Linear Regression
* Feature and target variable separation
* Train-test splitting
* Model training using Scikit-learn
* Making predictions on unseen data
* Regression line visualization
* Slope and intercept
* Model generalization
* End-to-end machine learning workflow

This project also provides a foundation for understanding more advanced concepts such as:

* Multiple Linear Regression
* Regression Metrics
* Feature Relationships
* Statistical Assumptions
* Model Evaluation
* Model Generalization

## 🚀 Conclusion

Although Simple Linear Regression is one of the simplest machine learning algorithms, implementing it from start to finish helped bridge the gap between **mathematical theory and practical machine learning**.

This project is part of my journey toward building a strong foundation in **Artificial Intelligence, Machine Learning, and Data Science**.

---

### 🔖 Topics

`Machine Learning` `Linear Regression` `Python` `Scikit-Learn` `Data Science` `Artificial Intelligence` `Supervised Learning`
