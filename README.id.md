# Klasifikasi Rating Ordinal Ulasan E-Commerce Bahasa Indonesia menggunakan Multinomial Naive Bayes

[🇺🇸 English](README.md) | [🇮🇩 Bahasa Indonesia](README.id.md)

![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python)
![License](https://img.shields.io/badge/License-MIT-orange)
![Status](https://img.shields.io/badge/Status-Final%20%2F%20Diarsipkan-success)

**Live Demo:** https://ordinal-rating-classification-naive-bayes.streamlit.app/

Repositori ini berisi implementasi final sekaligus model *baseline* eksperimental untuk skripsi mengenai **klasifikasi rating ordinal (1–5 bintang)** pada ulasan *e-commerce* berbahasa Indonesia menggunakan **Multinomial Naive Bayes**. *Pipeline* ini menggabungkan *text preprocessing*, ekstraksi fitur TF-IDF dengan *n-gram*, *resampling* SMOTE, dan *hyperparameter tuning* untuk mengevaluasi performa klasifikasi pada data rating yang tidak seimbang (*imbalanced*), dilengkapi dengan aplikasi web interaktif berbasis Streamlit.

<p align="center">
    <img src="images/streamlit-home.png" width="900" alt="Halaman Utama Streamlit">
</p>

## Status Skripsi

- **Status:** Selesai (Sidang skripsi, kelulusan, dan wisuda telah tuntas).
- **Posisi dalam Riset:** Implementasi akhir *machine learning* tradisional yang disertakan dalam naskah skripsi.

---

## Fitur Utama

- *Pipeline preprocessing* teks bahasa Indonesia secara menyeluruh
- Normalisasi bahasa gaul (*slang*) hibrida (1.320 entri)
- Ekstraksi fitur TF-IDF dengan evaluasi otomatis *n-gram*
- *Resampling* SMOTE menggunakan `ImbPipeline` yang bebas *data leakage*
- *Hyperparameter tuning* dengan `GridSearchCV`
- Aplikasi web interaktif menggunakan Streamlit

---

## Struktur Repositori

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

| Direktori / File | Keterangan |
|------------------|------------|
| `app.py` | Aplikasi web Streamlit |
| `data/` | Dataset (folder `raw/`) |
| `images/` | Gambar ilustrasi untuk README |
| `models/` | Artefak model terlatih |
| `resources/` | Kamus *slang* hibrida |
| `notebooks/` | *Notebook* utama eksperimen |

---

## Instalasi

```bash
git clone [https://github.com/erlangga-g/ordinal-rating-classification-naive-bayes.git](https://github.com/erlangga-g/ordinal-rating-classification-naive-bayes.git)
cd ordinal-rating-classification-naive-bayes
```

Buat *environment* Python terisolasi dan instal dependensi menggunakan `uv`:

```bash
uv venv --python 3.11
uv pip install -r requirements.txt
```

Jalankan aplikasi Streamlit secara lokal:

```bash
uv run streamlit run app.py
```

Atau jalankan Jupyter Lab untuk melihat proses eksperimen:

```bash
uv run jupyter lab
```

Buka *notebook*:

```text
notebooks/ordinal_rating_classification.ipynb
```

---

## Alur Eksperimen (*Pipeline*)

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

## Hasil Eksperimen

### Prediksi pada Streamlit

<p align="center">
    <img src="images/hasil1-streamlit.png" width="900" alt="Contoh Prediksi Streamlit 1">
</p>

<p align="center">
    <img src="images/hasil2-streamlit.png" width="900" alt="Contoh Prediksi Streamlit 2">
</p>

### Confusion Matrix

<p align="center">
    <img src="images/confusion_matrix_comparison_final.png" width="650" alt="Perbandingan Confusion Matrix">
</p>

### Studi Ablasi (*Ablation Study*)

<p align="center">
    <img src="images/ablation_study_5_scenarios.png" width="700" alt="Studi Ablasi 5 Skenario">
</p>

Evaluasi utama *pipeline* menggunakan **Macro F1-Score**, didukung oleh metrik Accuracy, Precision, Recall, Confusion Matrix, serta Stratified 10-Fold Cross Validation.

---

## Dataset & Sumber Daya

| Sumber Daya | Keterangan |
|-------------|------------|
| Tokopedia Product Reviews | Dataset awal: 40.607 ulasan (37.146 ulasan digunakan setelah *cleaning*) |
| Kamus Slang Bahasa Indonesia | Kamus publik Kaggle yang diperluas dengan kamus hibrida kustom |

- Dataset: https://www.kaggle.com/datasets/farhan999/tokopedia-product-reviews
- Kamus Slang: https://www.kaggle.com/datasets/sodolanangbjkatio/slang-indonesia

---

## Pustaka Utama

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

## Ucapan Terima Kasih

Proyek ini dibangun di atas dataset dan sumber daya linguistik publik dari Kaggle. Terima kasih kepada para pembuat sumber daya tersebut yang telah membagikannya secara terbuka.
