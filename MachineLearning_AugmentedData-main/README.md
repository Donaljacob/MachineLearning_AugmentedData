# MachineLearning_AugmentedData
 
# MachineLearning_AugmentedData 🚀

## 📌 Project Overview

This repository demonstrates machine learning workflows for augmented data analysis across multiple datasets. It includes data preprocessing, feature analysis, clustering, augmented data generation, and model evaluation using Jupyter notebooks.

The main focus is on using cluster-based augmentation and supervised learning to explore how synthetic or augmented data can improve model performance and dataset robustness.

## 📁 Notebooks and Datasets

- `OBESITY.ipynb` — Obesity dataset analysis and augmented data generation.
  - Dataset: `ObesityDataSet.csv`
  - Key steps: raw data loading, label encoding, scaling, feature importance, clustering (KMeans, Agglomerative), silhouette analysis, augmented sample generation, and classifier evaluation.

- `KIDNEY_DISEASE.ipynb` — Chronic kidney disease model analysis and augmentation experimentation.
  - Dataset: `chronic_kidney_disease.csv`
  - Key steps: data cleaning, type conversion, missing value handling, label encoding, scaling, feature importance, KMeans clustering, augmented data creation, and classification evaluation with RandomForest, Logistic Regression, and SVC.

- `LAND MINES.ipynb` — Land mines dataset clustering and augmentation.
  - Data source: UCI Land Mines dataset, loaded via `ucimlrepo`.
  - Key steps: dataset loading, exploratory analysis, scaling, KMeans clustering, augmented data generation from cluster prototypes, silhouette scoring, and regression/model comparison.

- `RICE CLASSIFICATION.ipynb` — Rice variety classification with feature selection and augmentation.
  - Dataset: `rice_classification.csv`
  - Key steps: data loading, imputation, scaling, correlation analysis, feature selection using SelectKBest and RFE, augmented data generation, and classification evaluation.

## 🧠 Supported Techniques

- Data cleaning and preprocessing
- Categorical encoding and numerical scaling
- Feature importance and selection
- Clustering methods: KMeans, AgglomerativeClustering, DBSCAN
- Augmented data generation based on cluster means and noise
- Model training and evaluation: RandomForest, LogisticRegression, SVC, DecisionTree, KNeighborsClassifier
- Evaluation metrics: accuracy, precision, recall, F1 score, ROC AUC, silhouette score, MSE, R2

## ▶️ How to Use

1. Open the repository in Jupyter Notebook or VS Code.
2. Install the required Python packages:
   - `pandas`
   - `numpy`
   - `matplotlib`
   - `seaborn`
   - `scikit-learn`
   - `ucimlrepo` (for `LAND MINES.ipynb`)
3. Open any notebook and run the cells step by step.
4. Review the visualizations, performance metrics, and augmentation results.

## 💡 Notes

- The notebooks are designed for experimentation with different augmentation and clustering strategies.
- Augmented data is generated to explore whether additional synthetic examples can improve model generalization and clustering quality.
- The notebooks contain domain-specific insights for obesity prediction, kidney disease classification, mine detection patterns, and rice variety classification.

