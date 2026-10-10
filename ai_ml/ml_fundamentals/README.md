# ML Fundamentals

A complete curriculum covering the mathematical foundations and practical implementation of classical machine learning — from first principles through production-grade feature engineering and model evaluation.

## Module Map

| Module | Topic | Key Concepts |
|--------|-------|-------------|
| [01_basics_of_ai_ml](./01_basics_of_ai_ml/) | Basics of AI and ML | AI vs ML vs DL, supervised/unsupervised/RL, bias-variance tradeoff, overfitting, cross-validation, regularization, gradient descent |
| [02_classical_ml_models](./02_classical_ml_models/) | Classical ML Models | Linear/logistic regression, decision trees, random forests, gradient boosting (XGBoost, LightGBM), SVM, k-NN, Naive Bayes, ensembles |
| [03_unsupervised_learning](./03_unsupervised_learning/) | Unsupervised Learning | K-Means, DBSCAN, hierarchical clustering, GMM, PCA, t-SNE, UMAP, autoencoders, anomaly detection |
| [04_model_evaluation](./04_model_evaluation/) | Model Evaluation | Confusion matrix, ROC-AUC, PR-AUC, regression metrics, cross-validation, Optuna, learning curves, calibration |
| [05_feature_engineering](./05_feature_engineering/) | Feature Engineering | Missing data imputation, encoding, scaling, feature selection, SMOTE, outlier handling, sklearn Pipelines, SHAP |

## Recommended Study Order

```
1. Basics of AI and ML      -- understand the problem before the tools
2. Classical ML Models      -- the core algorithms every ML engineer must know
3. Model Evaluation         -- know how to measure before you optimize
4. Unsupervised Learning    -- structure discovery without labels
5. Feature Engineering      -- the highest-leverage skill in applied ML
```

## Prerequisites

- Python 3.10+
- numpy, pandas, scikit-learn, matplotlib installed (`pip install numpy pandas scikit-learn matplotlib seaborn`)
- Optional: xgboost, lightgbm, optuna, shap, imbalanced-learn
- Basic probability and linear algebra (matrix multiplication, eigenvalues)
