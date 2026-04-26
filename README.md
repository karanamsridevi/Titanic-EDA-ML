# 🚢 Titanic EDA + Logistic Regression

## 📌 Project Overview

This project performs **Exploratory Data Analysis (EDA)** and builds a **Logistic Regression model** to predict passenger survival on the Titanic dataset.

---

## 🔍 Exploratory Data Analysis (EDA)

EDA is performed using:

* **Pandas** → data loading and cleaning
* **Matplotlib** → basic visualizations
* **Seaborn** → advanced statistical plots

### Key EDA Steps:

* Handling missing values (Age, Cabin, Embarked)
* Analyzing survival distribution
* Comparing survival by gender, class, and age
* Correlation heatmap

---

## 📊 Visualizations

* Count plots (Survival, Gender, Class)
* Histograms (Age distribution)
* Boxplots (Fare vs Class)
* Heatmap (feature correlation)

---

## 🤖 Machine Learning Model

### Logistic Regression

Used to predict whether a passenger survived or not.

### Steps:

* Data preprocessing (encoding categorical variables)
* Train-test split
* Model training using Logistic Regression

---

## 📉 Model Evaluation

### Confusion Matrix

Used to evaluate model performance:

* True Positives
* True Negatives
* False Positives
* False Negatives

### Metrics:

* Accuracy Score
* Precision
* Recall

---

## 🛠️ Technologies Used

* Python
* Pandas
* Matplotlib
* Seaborn
* Scikit-learn

---

## ▶️ How to Run

```bash
git clone https://github.com/your-username/titanic-logistic-eda.git
cd titanic-logistic-eda
pip install -r requirements.txt
jupyter notebook
```

---

## 📈 Output

* Cleaned dataset
* Visual insights
* Trained Logistic Regression model
* Confusion matrix and evaluation metrics

---

## 📜 Conclusion

* Logistic Regression performs well for binary classification
* Gender and class are key predictors
* EDA helps in understanding data patterns before modeling

---
