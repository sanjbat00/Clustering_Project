# Clustering_Project

eastwest-airlines-clustering/
│
├── data/
│   └── EastWestAirlines.csv
│
├── notebooks/
│   └── clustering_analysis.ipynb
│
├── src/
│   ├── preprocessing.py
│   ├── clustering.py
│   └── evaluation.py
│
├── outputs/
│   ├── plots/
│   └── results.csv
│
├── requirements.txt
├── README.md
└── .gitignore


Customer Segmentation using Clustering (EastWest Airlines)
 Project Overview

This project focuses on customer segmentation for an airline company using unsupervised machine learning (clustering) techniques. The goal is to identify distinct customer groups based on travel behavior and loyalty metrics to support targeted marketing and business decisions.

 Problem Statement

To segment airline customers into meaningful groups based on their travel patterns, credit card usage, and loyalty metrics, enabling personalized marketing strategies and improved customer retention.

 Dataset Description

The dataset contains customer-level information such as:

Balance (miles)
Bonus miles earned
Flight miles
Flight transactions
Days since last flight
Credit card usage
 Tech Stack
Python
Pandas, NumPy
Matplotlib, Seaborn
Scikit-learn
 Project Workflow
1. Data Preprocessing
Removed irrelevant columns (e.g., ID)
Checked for missing values
Standardized features using StandardScaler
2. Exploratory Data Analysis (EDA)
Statistical summary
Feature distributions
Correlation heatmap
3. Dimensionality Reduction
Applied PCA for visualization
4. Clustering Algorithms Used
K-Means Clustering
DBSCAN
Agglomerative (Hierarchical) Clustering
5. Model Evaluation
Compared models using Silhouette Score
 Results
Model	           Silhouette Score
KMeans	             .201
DBSCAN	             .189
Agglomerative	       .205

KMeans performed best due to well-separated and compact clusters.
