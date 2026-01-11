# Car Acceptability Classifier — Naive Bayes (Manual Implementation)

This project implements a simple **Naive Bayes classifier** in Python to predict the **acceptability** of cars based on categorical features such as:

- Purchase price
- Maintenance cost
- Number of doors
- Trunk size
- Safety rating

The classifier predicts whether a car is **"acceptable"** or **"unacceptable"**.

---

## 📌 Objective

The goal of this project is to manually illustrate how a Naive Bayes classifier works by:

1. Using a small training dataset.
2. Computing:
   - Prior probabilities of each class
   - Likelihood probabilities for each feature value
3. Classifying unseen test samples.
4. Calculating classification errors and the overall error rate.

No machine learning libraries (e.g., scikit-learn) are used — everything is implemented manually to understand the math behind Naive Bayes.

---

## 🧩 Dataset Description

### Training Data

Each training record contains car characteristics plus the final label:

```python
{'Purchase': 'high', 'Maintenance': 'medium', 'Doors': 4, 'Safety': 'medium', 'Acceptability': 'acceptable'}
