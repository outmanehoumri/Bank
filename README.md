# Predictive Modeling of Bank Term Deposit Subscriptions

**Specialized Master’s in Intelligent Systems for Education**  
**Final Project Report** – 2026

**Auteur** : Outmane Houmri  
**Superviseur** : Dr. ABDELLAOUI

## 📋 Objectif du projet
Analyse comparative de plusieurs modèles de Machine Learning pour prédire si un client va souscrire à un dépôt à terme suite à une campagne de télémarketing (dataset `bank.csv` – 11 162 enregistrements).

## 🎯 Modèles comparés
- **Pipelines** : Minimal / Standard / Advanced
- **Modèles classiques** : Decision Tree, Random Forest, SVM
- **Ensembles avancés** : Gradient Boosting, XGBoost, LightGBM
- **Interprétabilité** : SHAP (Random Forest + XGBoost)

## 📊 Meilleurs résultats (extrait)
| Modèle              | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
|---------------------|----------|-----------|--------|----------|---------|
| XGBoost             | **0.8012** | 0.7876    | 0.7994 | **0.7935** | 0.8763 |
| LightGBM            | 0.7949   | 0.7791    | 0.7966 | 0.7878   | 0.8754 |
| Gradient Boosting   | 0.7953   | 0.7814    | 0.7938 | 0.7875   | 0.8716 |
| SVM                 | 0.7788   | 0.76      | 0.79   | 0.77     | -       |

*(Voir le rapport complet (en anglais) dans mon linkedin pour tous les détails et matrices de confusion)*

## 📁 Structure du projet
