# R515B Thermodynamic Properties Prediction with ML and SMOGN

This repository contains a machine learning study focused on predicting the thermodynamic properties (Enthalpy, Entropy, Specific Volume) of the **R515B refrigerant**. The methodology is based on the research paper: *"Increasing the prediction efficacy of the thermodynamic properties of R515B refrigerant with machine learning algorithms using SMOGN data augmentation method"*.

## 🚀 Overview

Predicting thermodynamic properties accurately is crucial for refrigeration and energy systems analysis. This project utilizes:
- **SMOGN (Synthetic Minority Over-sampling Technique for Regression with Gaussian Noise)** to augment the dataset and improve prediction accuracy for rare value ranges.
- **5 Machine Learning Algorithms**: XGBoost, KNN, Random Forest, LightGBM, and CatBoost.
- **3 Thermodynamic States**: Superheated Vapor, Saturated Vapor, and Saturated Liquid.

## 📂 Project Structure

- `data/`: Original Excel data files for R515B saturated and superheated properties.
- `notebooks/`: The main Jupyter Notebook (`R515B_ML_SMOGN_Analysis.ipynb`) containing the full analysis.
- `results/`: Output results including `sonuclar_final.csv` and performance plots in `figures/`.
- `docs/`: Reference articles and documentation.
- `scripts/`: Python scripts for project management, data inspection, and notebook generation.
- `logs/`: Execution logs and temporary outputs.

## 🛠️ Requirements

To run the analysis, install the following dependencies:
```bash
pip install pandas numpy matplotlib seaborn scikit-learn smogn xgboost lightgbm catboost openpyxl
```

## 📊 Methodology

1. **Data Preprocessing**: Loading and cleaning thermodynamic data (T, P, h, s, vv).
2. **EDA**: Visualizing property distributions and correlation matrices.
3. **Data Augmentation**: Applying SMOGN to handle data imbalance and sparse regions.
4. **Model Training**: Comparing 5 different regression models using 70/30 train-test split.
5. **Evaluation**: Metrics include RMSE, MAPE (%), and R².
6. **Reproduction**: All experiments use `SEED=42` for consistent results.

## 📈 Key Results

The study achieves high accuracy across all thermodynamic properties, with R² values frequently exceeding **0.99**. The integration of SMOGN has been shown to stabilize results and improve performance in critical regions.

## 📄 License
This project is for educational purposes as part of the Data Engineering midterm assignment.
