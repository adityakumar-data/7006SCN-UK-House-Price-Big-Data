# 7006SCN – Machine Learning & Big Data Project

## Project Title
UK House Price Big Data Analysis

## Dataset
UK Land Registry Price Paid Dataset  
Approximately 30 million records (>5GB raw CSV).

## Project Objective
The objective of this project is to design and implement a scalable big data pipeline using PySpark to:
- Perform large-scale data ingestion and validation
- Apply feature engineering techniques
- Train distributed machine learning models
- Evaluate model performance using statistical metrics
- Analyse scalability using strong and weak scaling

## Technologies Used
- PySpark (Spark MLlib)
- Python (pandas, numpy, scikit-learn)
- Jupyter Notebook
- Tableau Public

## Project Structure
- notebooks/ → Development notebooks (ingestion, features, modelling, evaluation)
- data/ → Sample dataset and Tableau CSV exports
- models/ → Saved Spark pipeline models
- results/ → Evaluation summaries
- tableau/ → Tableau workbook

## Reproducibility
To reproduce the workflow:
1. Install dependencies from requirements.txt
2. Run notebooks in order:
   - 1_data_ingestion.ipynb
   - 2_feature_engineering.ipynb
   - 3_model_training.ipynb
   - 4_evaluation.ipynb

## Tableau Dashboard
Public Link:
https://public.tableau.com/views/7006SCNUKHousePriceBigDataAnalysis/ProjectNavigation?:language=en-GB&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link