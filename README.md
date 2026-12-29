# ICU Patient Survival Prediction with Apache Spark

**Big Data & IoT course project: a distributed PySpark pipeline that cleans clinical ICU records and predicts in-hospital mortality with Spark MLlib.**

![Apache Spark](https://img.shields.io/badge/Apache%20Spark-3.5-E25A1C?logo=apachespark&logoColor=white)
![PySpark](https://img.shields.io/badge/PySpark-MLlib-3776AB?logo=python&logoColor=white)
![Spark SQL](https://img.shields.io/badge/Spark-SQL-4479A1)
![Google Colab](https://img.shields.io/badge/Google%20Colab-notebook-F9AB00?logo=googlecolab&logoColor=white)

---

## Overview

Intensive care units collect large volumes of patient data: demographics, vital signs, lab results and APACHE severity scores. This project shows how a big-data stack can turn that raw data into an early-warning signal for **in-hospital death (`hospital_death`)**.

The whole workflow, from cleaning to modelling, runs on **Apache Spark**, so it scales from a notebook to a cluster without code changes.

## Pipeline

```
Raw CSV ─► Spark DataFrame ─► Missing-value handling ─► Outlier analysis ─► Spark SQL exploration
        ─► Feature engineering ─► 70/30 train-test split ─► MLlib models ─► Evaluation
```

1. **Ingestion:** load the CSV into a Spark DataFrame with schema inference.
2. **Missing values:**
   - numeric columns imputed with Spark ML `Imputer`;
   - categorical columns filled with their most frequent category.
3. **Outlier analysis:** Z-score and IQR (1.5 × IQR) methods applied across all numeric columns.
4. **Exploration:** ad-hoc queries with **Spark SQL** on a temporary view.
5. **Feature engineering:**
   - `StringIndexer` for 7 categorical fields (ethnicity, gender, ICU admit source, stay type, ICU type, APACHE body systems);
   - `VectorAssembler` to build the feature vector, with identifiers excluded.
6. **Modelling and evaluation:** four MLlib models trained on a seeded 70/30 split.

## Results

| Model | Task | Result |
|---|---|---|
| **Gradient-Boosted Trees** (10 iterations) | Classification | **92.24% accuracy** |
| Logistic Regression | Classification | 92.13% accuracy |
| Random Forest (20 trees) | Classification | 91.96% accuracy |
| Linear Regression | Risk score (baseline) | RMSE 0.248 · MAE 0.144 · R² 0.21 |

**Takeaway:** tree ensembles and logistic regression perform almost identically. Because most ICU patients survive, accuracy alone overstates performance. Recall on the minority class and ROC AUC are the natural next metrics to add.

## Tech stack

Apache Spark 3.5 · PySpark (DataFrame API, Spark SQL, MLlib) · findspark · Google Colab

## How to run

1. Open `pateient_survival (1).ipynb` in [Google Colab](https://colab.research.google.com/).
2. Run the installation cells (`findspark`, `pyspark`).
3. Download the ICU patient survival dataset (for example, the public *Patient Survival Prediction* dataset on Kaggle). Upload it to Google Drive.
4. Update the path in the **Load data** cell, then run all cells.

> **Note:** `hotel_bookings.csv` in this repository is not the dataset used for the results above. The notebook's results come from the ICU patient dataset, whose columns include `hospital_death`, the `apache_*` scores and `icu_type`.

## Repository structure

| File | Description |
|---|---|
| `pateient_survival (1).ipynb` | End-to-end PySpark notebook: cleaning, SQL, feature engineering, models |
| `hotel_bookings.csv` | Additional dataset kept from the course work (not used by the notebook's results) |

## Disclaimer

This is an academic project for learning big-data tooling. It is not a validated clinical decision tool.

## Author

**Saikat Sarkar** · B.Sc. in Computer Science & Engineering, Daffodil International University

[Portfolio](https://saikat428.github.io) · [LinkedIn](https://www.linkedin.com/in/saikat28/) · [GitHub](https://github.com/Saikat428)
