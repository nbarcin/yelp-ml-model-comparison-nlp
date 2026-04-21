# ⭐ Yelp Sentiment Analysis with Machine Learning

This project performs sentiment analysis on Yelp reviews using natural language processing (NLP) and machine learning techniques.

---

## 📊 Project Overview

Understanding customer sentiment is essential for improving products and services. In this project, we analyze Yelp reviews and classify them as **positive** or **negative**.

To simplify the problem, we focus on extreme ratings:
- 1-star reviews → Negative (0)
- 5-star reviews → Positive (1)

---

## 📁 Dataset

The dataset contains Yelp user reviews and ratings.

- Text reviews (input)
- Star ratings (target)

Preprocessing steps:
- Removed neutral reviews (3 stars)
- Converted labels into binary classes (0 and 1)

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- NLP (Text Preprocessing)
- CountVectorizer

---

## ⚙️ Workflow

1. Data Cleaning
2. Text Preprocessing
   - Lowercasing
   - Removing punctuation & numbers
   - Tokenization & Lemmatization
3. Feature Extraction (Bag of Words)
4. Model Training
5. Model Evaluation
6. Model Comparison

---

## 🧠 Models Evaluated

- Logistic Regression
- Multinomial Naive Bayes
- Gradient Boosting
- AdaBoost
- Random Forest
- Decision Tree
- Bernoulli Naive Bayes
- K-Nearest Neighbors

---

## 🚀 Results

| Model | Accuracy | Precision | Recall | F1 Score |
|------|--------|----------|--------|---------|
| **Logistic Regression** | **0.9723** | 0.9723 | 0.9723 | 0.9723 |
| MultinomialNB | 0.9624 | 0.9624 | 0.9624 | 0.9624 |
| Gradient Boosting | 0.9426 | 0.9426 | 0.9426 | 0.9426 |
| AdaBoost | 0.9298 | 0.9298 | 0.9298 | 0.9298 |
| Random Forest | 0.9269 | 0.9269 | 0.9269 | 0.9269 |
| Decision Tree | 0.9190 | 0.9190 | 0.9190 | 0.9190 |
| BernoulliNB | 0.9004 | 0.9004 | 0.9004 | 0.9004 |
| KNN | 0.8983 | 0.8983 | 0.8983 | 0.8983 |

---

## 🎯 Key Insights

- **Logistic Regression achieved the best performance (~97%)**
- Linear models perform exceptionally well on high-dimensional sparse text data
- Naive Bayes also shows strong performance for text classification
- Tree-based models underperform compared to linear models in NLP tasks
