# ML Course Notebooks — learning log

My learning path in Python for data science and machine learning, following the Udemy course **"Python for Machine Learning & Data Science Masterclass"** by **Jose Portilla / Pierian Data** (Russian-language edition).

This repository contains **only my own notebooks**. The course's lecture notebooks, exercise templates, solutions and datasets are copyrighted by Pierian Data and are **not** included — if you want them, take the course.

## English

### What this is
A learning log: the course syllabus (23 sections) with my progress notes, and the notebooks I typed myself in Google Colab while working through the lectures.

```mermaid
flowchart LR
    py[Python & NumPy] --> pd[pandas] --> viz[Matplotlib & Seaborn] --> eda[Capstone: data analysis]
    eda --> sup[Supervised ML<br/>regression, KNN, SVM, trees, boosting]
    sup --> nlp[Naive Bayes & NLP]
    nlp --> uns[Unsupervised ML<br/>K-means, hierarchical, DBSCAN, PCA]
```

### Notebooks in this repo
| Notebook | Topic | What I practised |
|---|---|---|
| [`notebooks/01-numpy-arrays-practice.ipynb`](notebooks/01-numpy-arrays-practice.ipynb) | NumPy | creating arrays, `arange` / `linspace` / `eye`, random arrays, `reshape`, `argmax`, slicing, views vs copies, 2-D indexing, boolean masks, vectorised math |
| [`notebooks/02-pandas-series-dataframes-practice.ipynb`](notebooks/02-pandas-series-dataframes-practice.ipynb) | pandas | `Series` from lists/dicts, index alignment and `fill_value`, `DataFrame` creation, `loc` / `iloc`, computed columns, `drop`, `set_index`, `concat`, boolean filtering (`&`, `\|`, `isin`), `apply` with functions and lambdas |

Large outputs are cleared; the pandas notebook expects `tips.csv` next to it (see *Datasets*).

### Course syllabus (23 sections)
| # | Section | Key topics |
|---|---|---|
| 1 | Python crash course | data types, lists/dicts/tuples, functions, lambda, comprehensions |
| 2 | NumPy | arrays, indexing, operations — **notes: notebook 01** |
| 3 | pandas | Series, DataFrames, filtering, missing data, groupby, merge, text & time methods, I/O, pivot tables — **notes: notebook 02** |
| 4 | Matplotlib | figures, subplots, styling |
| 5 | Seaborn | scatter, distribution, categorical, comparison and matrix plots, grids |
| 6 | Capstone project: data analysis | EDA of movie ratings (Fandango) |
| 7 | Machine learning overview | supervised vs unsupervised, ML workflow |
| 8 | Linear regression | simple & multiple regression, scikit-learn, polynomial regression, Ridge / Lasso / ElasticNet |
| 9 | Feature engineering | outliers, missing data, categorical encoding |
| 10 | Cross-validation & grid search | train/validation/test, `cross_val_score`, `GridSearchCV` |
| 11 | Logistic regression | binary and multiclass, metrics, ROC / precision-recall |
| 12 | K-nearest neighbours | KNN classification, choosing *k*, pipelines |
| 13 | Support vector machines | SVC, SVR, kernels |
| 14 | Decision trees | tree structure, Gini, visualisation |
| 15 | Random forests | classification and regression, OOB, feature importance |
| 16 | Boosted trees | AdaBoost, gradient boosting |
| 17 | Supervised learning capstone | churn prediction with tree methods |
| 18 | Naive Bayes & NLP | bag of words, TF-IDF, text classification |
| 19 | Unsupervised learning overview | clustering vs dimensionality reduction |
| 20 | K-means clustering | elbow method, colour quantisation, country clustering |
| 21 | Hierarchical clustering | dendrograms, agglomerative clustering |
| 22 | DBSCAN | `eps` / `min_samples`, outlier detection |
| 23 | PCA | manual implementation, scikit-learn PCA, explained variance |

### Datasets
No data files are included. The course works with public datasets; the classic ones are available from:
- **seaborn** built-in datasets: `tips`, `mpg`, `diamonds`, `penguins`, `iris` (`seaborn.load_dataset(...)`);
- **Kaggle**: Hotel Booking Demand, Ames Housing, Telco Customer Churn, FIFA players, Students Performance;
- **UCI Machine Learning Repository**: Sonar (Mines vs Rocks), Mushroom, Wine Quality, Banknote Authentication, Bank Marketing, Adult (census income), Wholesale Customers, Heart Disease;
- **ISLR** (*An Introduction to Statistical Learning*): Advertising.

### How to run
```bash
pip install numpy pandas jupyter
jupyter notebook notebooks/
```
or open the notebooks in Google Colab.

> No credentials or private data. The notebooks are mine; the course and its materials belong to Pierian Data.

## Русский

### Что это
Журнал обучения по курсу **«Python для Machine Learning и Data Science»** (Jose Portilla / Pierian Data, Udemy, русская версия): программа курса из 23 разделов и ноутбуки, которые я сам набирал в Google Colab по ходу лекций.

Материалы курса (лекционные ноутбуки, упражнения, решения, датасеты) защищены авторским правом Pierian Data и в репозиторий **не входят**.

### Мои ноутбуки
- `notebooks/01-numpy-arrays-practice.ipynb` — массивы NumPy: создание, `reshape`, срезы, копии, булевы маски, векторные операции.
- `notebooks/02-pandas-series-dataframes-practice.ipynb` — pandas: `Series`, `DataFrame`, `loc` / `iloc`, вычисляемые колонки, фильтрация, `apply`. Выводы очищены; нужен файл `tips.csv` (версия классического датасета *tips*, см. `seaborn.load_dataset('tips')`).

### Разделы курса
Python, NumPy, pandas, Matplotlib, Seaborn, проект по анализу данных, обзор ML, линейная регрессия (полиномиальная, Ridge/Lasso/ElasticNet), feature engineering, кросс-валидация и GridSearch, логистическая регрессия, KNN, SVM, деревья решений, случайный лес, бустинг (AdaBoost, Gradient Boosting), проект по supervised learning, наивный Байес и NLP, обзор unsupervised learning, K-means, иерархическая кластеризация, DBSCAN, PCA.

### Датасеты
В репозитории нет данных. Публичные источники: встроенные датасеты seaborn, Kaggle (Hotel Booking Demand, Ames Housing, Telco Customer Churn), UCI Machine Learning Repository (Sonar, Mushroom, Wine Quality и др.).

---

**Skills:** Python, NumPy, pandas, Jupyter / Google Colab, data manipulation, (course topics:) Matplotlib, Seaborn, scikit-learn, regression, classification, clustering, PCA, NLP basics
