# Ordinal Rating Classification of Indonesian E-Commerce Reviews using Multinomial Naive Bayes

[🇺🇸 English](README.md) | [🇮🇩 Bahasa Indonesia](README.id.md)

![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python)
![License](https://img.shields.io/badge/License-MIT-orange)
![Status](https://img.shields.io/badge/Status-Final%20%2F%20Archived-success)

**Live Demo:** https://ordinal-rating-classification-naive-bayes.streamlit.app/

This repository contains the final implementation and experimental baseline for an undergraduate thesis (*skripsi*) on **ordinal rating classification (1–5 stars)** for Indonesian e-commerce reviews using **Multinomial Naive Bayes**. The pipeline combines text preprocessing, TF-IDF with n-gram features, SMOTE resampling, and hyperparameter tuning to evaluate classification performance on imbalanced rating data, paired with an interactive Streamlit web application.

<p align="center">
    <img src="images/streamlit-home.png" width="900" alt="Streamlit Home">
</p>

## Thesis Status

- **Status:** Completed (Undergraduate Thesis Defense, Graduation, and Commencement / *Sidang, Lulus & Wisuda* completed).
- **Role in Research:** Serves as the traditional machine learning baseline compared against an IndoBERT ordinal classification model.

---

## Features

- Complete Indonesian NLP preprocessing pipeline
- Hybrid slang normalization (1,320 entries)
- TF-IDF with automated n-gram evaluation
- SMOTE resampling with leakage-free `ImbPipeline`
- Hyperparameter tuning using GridSearchCV
- Interactive Streamlit web application

---

## Repository Structure

```text
ordinal-rating-classification-naive-bayes/
├── app.py
├── data/
│   └── raw/
├── images/
├── models/
├── notebooks/
├── resources/
├── requirements.txt
├── README.md
├── README.id.md
└── LICENSE
```

| Directory / File | Description |
|----------------|-------------|
| `app.py` | Streamlit web application |
| `data/` | Dataset (`raw/` directory) |
| `images/` | README figures |
| `models/` | Trained model artifacts |
| `resources/` | Hybrid slang dictionary |
| `notebooks/` | Main experiment notebook |

---

## Installation

```bash
git clone [https://github.com/erlangga-g/ordinal-rating-classification-naive-bayes.git](https://github.com/erlangga-g/ordinal-rating-classification-naive-bayes.git)
cd ordinal-rating-classification-naive-bayes
```

Create an isolated Python environment and install dependencies using `uv`:

```bash
uv venv --python 3.11
uv pip install -r requirements.txt
```

Run the Streamlit app locally:

```bash
uv run streamlit run app.py
```

Or launch Jupyter Lab to inspect the experiments:

```bash
uv run jupyter lab
```

Open:

```text
notebooks/ordinal_rating_classification.ipynb
```

---

## Experimental Pipeline

```text
Dataset
   ↓
Cleaning
   ↓
Slang Normalization
   ↓
Tokenization
   ↓
Stopword Removal
   ↓
Stemming
   ↓
TF-IDF + N-Gram
   ↓
SMOTE
   ↓
GridSearchCV
   ↓
Multinomial Naive Bayes
   ↓
Evaluation
```

---

## Experimental Results

### Streamlit Prediction

<p align="center">
    <img src="images/hasil1-streamlit.png" width="900" alt="Streamlit Prediction Example 1">
</p>

<p align="center">
    <img src="images/hasil2-streamlit.png" width="900" alt="Streamlit Prediction Example 2">
</p>

### Confusion Matrix

<p align="center">
    <img src="images/confusion_matrix_comparison_final.png" width="650" alt="Confusion Matrix Comparison">
</p>

### Ablation Study

<p align="center">
    <img src="images/ablation_study_5_scenarios.png" width="700" alt="Ablation Study across 5 Scenarios">
</p>

The pipeline is evaluated primarily using **Macro F1-Score**, supported by Accuracy, Precision, Recall, Confusion Matrix, and Stratified 10-Fold Cross Validation.

---

## Dataset & Resources

| Resource | Description |
|----------|-------------|
| Tokopedia Product Reviews | Original dataset: 40,607 reviews (37,146 used after cleaning) |
| Indonesian Slang Dictionary | Public Kaggle dictionary extended with a custom hybrid dictionary |

- Dataset: https://www.kaggle.com/datasets/farhan999/tokopedia-product-reviews
- Slang Dictionary: https://www.kaggle.com/datasets/sodolanangbjkatio/slang-indonesia

---

## Main Libraries

- scikit-learn
- imbalanced-learn
- pandas
- NumPy
- NLTK
- Sastrawi
- Matplotlib
- Joblib
- Streamlit

---

## Acknowledgments

This project builds upon publicly available datasets and linguistic resources from Kaggle. Sincere thanks to the original authors for making these resources openly available.
