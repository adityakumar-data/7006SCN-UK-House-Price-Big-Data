# 7006SCN – Machine Learning & Big Data  
## UK House Price Prediction Using Distributed Machine Learning

---

## Project Overview

This project implements a scalable machine learning pipeline using PySpark on the UK Land Registry Price Paid dataset. The dataset contains over 30 million property transactions and exceeds 5GB in raw CSV format.

The objective of this project is to apply big data engineering and distributed machine learning techniques to analyse and predict house prices efficiently.

---

## Dataset

Source: UK Land Registry – Price Paid Data  
Size: >5GB (CSV format)  
Records: 30M+  
Features: 10+ attributes  
Target Variable: Property Sale Price  

The dataset satisfies the Big Data requirements of the module (≥1GB and >10 features).

---

## Technologies Used

- PySpark (Spark MLlib)
- Python (pandas, numpy, scikit-learn)
- Jupyter Notebook
- Tableau Public
- Parquet (partitioned storage)

---

## Data Engineering Pipeline

- Schema-based CSV ingestion
- Data validation and cleaning
- Log transformation of target variable
- One-Hot Encoding of categorical features
- VectorAssembler for feature creation
- Partitioned Parquet storage (by year and month)
- Caching strategy using persist()/unpersist()
- Shuffle partition tuning
- Spark UI monitoring for performance optimisation

---

## Machine Learning Models

The following regression models were implemented:

1. Linear Regression (baseline)
2. Decision Tree Regressor
3. Random Forest Regressor
4. Gradient Boosted Tree Regressor

Hyperparameter tuning was performed using Spark MLlib’s CrossValidator with controlled parallelism.

A scikit-learn single-node baseline was used for comparison.

---

## Model Evaluation

Models were evaluated using:

- RMSE (Root Mean Squared Error)
- MAE (Mean Absolute Error)
- R² Score
- Bootstrap stability checks

A temporal train/validation/test split was applied to prevent data leakage.

---

## Scalability Analysis

### Strong Scaling
Runtime was measured with fixed dataset size and increasing computational resources. Results showed decreasing runtime, indicating effective parallelisation.

### Weak Scaling
Runtime was analysed by increasing dataset size along with computational resources. Results showed stable distributed performance with moderate runtime growth.

Main bottlenecks identified:
- Shuffle-heavy operations
- Disk I/O
- Network communication overhead

---

## Tableau Dashboards

The project includes four interactive dashboards:

1. Data Quality & Pipeline Monitoring
2. Model Performance Comparison
3. Business Insights & Regional Trends
4. Scalability & Cost Analysis

Tableau Public Link:

https://public.tableau.com/views/7006SCNUKHousePriceBigDataAnalysis/ProjectNavigation?:language=en-GB&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link

---

## Project Structure
7006SCN_Project/
│
├── notebooks/
│ ├── 1_data_ingestion.ipynb
│ ├── 2_feature_engineering.ipynb
│ ├── 3_model_training.ipynb
│ └── 4_evaluation.ipynb
│
├── data/
├── models/
├── results/
├── tableau/
├── README.md


---

## Reproducibility

To reproduce the workflow:

1. Install dependencies from `requirements.txt`
2. Run notebooks in order:
   - 1_data_ingestion.ipynb
   - 2_feature_engineering.ipynb
   - 3_model_training.ipynb
   - 4_evaluation.ipynb

---

## Author

Aditya Kumar  
MSc Data Science  
Coventry University  
Module: 7006SCN – Machine Learning & Big Data
