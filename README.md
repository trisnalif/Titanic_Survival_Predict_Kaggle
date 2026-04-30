# 🚢 Titanic Survival Prediction

## 📌 Project Overview

This project aims to predict whether a passenger survived the Titanic disaster using Machine Learning techniques.

The dataset is sourced from the classic Kaggle competition and contains passenger information such as age, gender, socio-economic class, and other relevant attributes.

---

## 🎯 Objective

Build a classification model to predict:

* **0** → Did not survive
* **1** → Survived

The evaluation metric used is **Accuracy Score**.

---

## 📂 Dataset

The dataset consists of:

* `train.csv` → training data (with survival labels)
* `test.csv` → test data (without labels)

Data size:

* Train: 891 passengers
* Test: 418 passengers

---

## 🧠 Workflow

### 1. Data Understanding & EDA

Exploratory Data Analysis was conducted to identify patterns and relationships between features and survival, including:

* Gender
* Passenger Class
* Age
* Fare
* Family Size

---

### 2. Data Preprocessing

* Handling missing values:

  * Age → median
  * Embarked → mode
  * Fare → median
* Encoding categorical variables:

  * One-Hot Encoding (`Sex`, `Embarked`)
* Dropping irrelevant features:

  * `Name`, `Ticket`, `Cabin`

---

### 3. Feature Engineering

Additional features were created to improve model performance:

* **FamilySize** = SibSp + Parch + 1
* **IsAlone** → indicates whether a passenger is traveling alone
* **FarePerPerson** = Fare / FamilySize
* **Log Transformation of Fare** → reduces the impact of outliers

---

### 4. Modeling

Models used:

* Logistic Regression (baseline)
* Random Forest Classifier (final model)

---

### 5. Pipeline & Optimization

To enhance performance and maintain consistency:

* Implemented **Scikit-learn Pipeline**
* Used **ColumnTransformer** for preprocessing
* Performed hyperparameter tuning with **GridSearchCV**
* Applied **Cross Validation (CV = 5)**

---

## 📊 Model Performance

| Model                     | Accuracy    |
| ------------------------- | ----------- |
| Logistic Regression       | ~72%        |
| Random Forest (baseline)  | ~77%        |
| Random Forest (optimized) | **~80–83%** |

---

## 🔍 Key Insights

* **Gender (Sex)** is the most influential factor
* Passengers in **higher classes (Pclass 1)** had higher survival rates
* **Fare** reflects socio-economic status and correlates with survival
* **Women and children** were prioritized during evacuation
* Family size influences survival probability

---

## 📈 Visualizations

Key visualizations include:

* Survival rate by Gender
* Survival by Passenger Class
* Fare vs Survival
* Age distribution
* Feature Importance (Random Forest)

---

## 🚀 Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Seaborn

---

## 📁 Project Structure

```id="a8k21v"
├── data/
│   ├── train.csv
│   └── test.csv
├── notebook/
│   └── Titanic-Survival_Predict.ipynb
├── submission.csv
└── README.md
```

---

## 🧪 How to Run

1. Clone the repository:

```id="m9wq3k"
git clone https://github.com/your-username/titanic-survival-prediction.git
```

2. Install dependencies:

```id="gq3h2m"
pip install -r requirements.txt
```

3. Run the notebook:

```id="8kjx9l"
jupyter notebook
```

---

## 💡 Conclusion

The optimized Random Forest model achieved an accuracy of approximately **80%+**, demonstrating that feature engineering and proper preprocessing significantly improve model performance.

---

## 👤 Author

**Alif Trisnawan**
Electrical Engineering Graduate | Aspiring Data Analyst

---

## ⭐ Notes

This project is part of a learning journey in Data Science and Machine Learning, showcasing end-to-end workflow from data preprocessing to model evaluation.
