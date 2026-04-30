# 📊 Tweet Engagement Prediction Project

## 📌 Overview

This project focuses on predicting tweet engagement (measured via **number of likes**) using textual and structural features. The workflow includes:

1. Exploratory Data Analysis (EDA)
2. Feature Engineering (TF-IDF + semantic features)
3. Baseline Modelling
4. Advanced Modelling and performance improvements

The goal is to understand **what drives virality** and build models that can predict engagement effectively.

---

## 📂 Dataset

The dataset (`data.csv`) contains the following columns:

* `keyword`: Topic/category of the tweet
* `tweets`: Text content of the tweet
* `likes`: Number of likes (target variable)

---

## 🔍 1. Exploratory Data Analysis (EDA)

### Key Observations

* Dataset contains **32 unique keywords**, each well-represented.
* A large portion of tweets (~50%) have **0 likes**, indicating:

  * Highly **skewed distribution**
  * Presence of many low-engagement tweets
* Engagement distribution is **long-tailed**, with few viral tweets.

### Data Cleaning

* Removed duplicate rows (~4000+ duplicates)
* Removed null tweet entries
* Ensured consistency in text data

### Insights

* Engagement varies significantly across keywords
* Log transformation (`log(1 + likes)`) improves distribution for modelling
* Certain keywords (e.g., trending topics) show higher median engagement

---

## ⚙️ 2. Feature Engineering

### Text Features

* **TF-IDF Vectorization**

  * Converts tweets into numerical vectors
  * Captures word importance

### Additional Features

* Keyword-based grouping
* Structural features (implicit from text representation)

---

## 🤖 3. Baseline Modelling

### Approach

* Split data into **train-test sets**
* Predict `likes` using regression models

### Models Used

* Linear Regression (baseline)
* Other sklearn regressors (as applicable)

### Evaluation Metrics

* **MAE (Mean Absolute Error)**
* **log-RMSE**

### Key Findings

* Baseline models struggle due to:

  * Heavy skew in target variable
  * Sparse textual representation
* Log transformation improves stability

---

## 🚀 4. Advanced Modelling

### Improvements Introduced

* Better feature representations
* More expressive models

### Techniques

* Enhanced vectorization / embeddings
* Model tuning and experimentation

### Observations

* Performance improves over baseline
* Models capture **semantic patterns better**
* Still limited by:

  * Noise in tweets
  * High variance in engagement

---

## 📈 Final Insights

* Tweet engagement is **highly unpredictable**
* Content alone is not sufficient — external factors matter
* However:

  * Certain keywords consistently perform better
  * Text features provide useful signals

---

## ▶️ How to Run the Project

1. Upload `data.csv` into both notebooks.

2. Run the notebooks separately:

   * **EDA & Baseline Notebook** → Performs data analysis, cleaning, and baseline modelling
   * **Advanced Modelling Notebook** → Performs enhanced feature engineering and improved modelling


---

## 🧪 Notes

* Use **log-transformed target** for better performance
* More advanced models can further improve results


---

## 📌 Conclusion

This project demonstrates:

* Challenges of modelling social media engagement
* Importance of feature engineering
* Limitations of purely text-based prediction

Future improvements can include:

* User-level features
* Temporal patterns

---
