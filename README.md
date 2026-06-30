# Quick Machine Learning Modeling Tutorial with Python & Scikit-Learn

This repository contains a comprehensive, hands-on introductory notebook to **Scikit-Learn (sklearn)**. It covers an end-to-end machine learning pipeline, focusing on supervised learning (classification) using patient medical data.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mrdbourke/zero-to-mastery-ml/blob/master/section-2-data-science-and-ml-tools/introduction-to-scikit-learn.ipynb)

---

## 🚀 What This Notebook Covers

The tutorial breaks down the standard **6-step Machine Learning Framework** using Scikit-Learn:

1. **Getting the Data Ready:** Importing data, handling features (`X`) and labels (`y`), and splitting them into training and testing sets.
2. **Choosing the Right Estimator/Algorithm:** Setting up a model suitable for classification problems (`RandomForestClassifier`).
3. **Fitting the Model:** Training the estimator on training data to discover underlying patterns.
4. **Evaluating predictions:** Making predictions on unseen test data and measuring performance using metrics like **Accuracy**, **Confusion Matrix**, and **Classification Report** (Precision, Recall, F1-Score).
5. **Improving through Experimentation:** Hyperparameter tuning (adjusting `n_estimators`) and validating stability via **5-Fold Cross-Validation**.
6. **Saving and Loading Models:** (Covered in the workflow sequence) Exporting trained models for production/deployment.

---

## 📊 Dataset Used

* **Heart Disease Dataset (`heart-disease.csv`):** Anonymized patient medical records used to classify whether a patient has heart disease (`target=1`) or not (`target=0`).
* Data is fetched dynamically within the notebook directly from the raw data source URL.

---

## 🛠️ Prerequisites & Tech Stack

Make sure you have the following core Python libraries installed. The notebook requires **Scikit-Learn 1.5.1 or newer**.

* **Python 3.11+**
* **Scikit-Learn >= 1.5.1**
* **NumPy**
* **Pandas**
* **Matplotlib**

To install dependencies, run:
```bash
pip install numpy pandas matplotlib scikit-learn
