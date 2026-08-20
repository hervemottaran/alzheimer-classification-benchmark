# Alzheimer's Disease Classification Benchmark

**Comparative evaluation of 11 machine learning classifiers on a synthetic health dataset**

[![KNIME](https://img.shields.io/badge/KNIME%20Analytics%20Platform-5.9-FDD800?logo=knime&logoColor=000000)](https://www.knime.com/knime-analytics-platform)
[![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)](https://jupyter.org/)

This project compares a broad set of classification algorithms for Alzheimer's disease detection using demographic, lifestyle, clinical and cognitive variables. The complete machine learning pipeline—from data preparation and feature selection to cross-validation, tuning and evaluation—was built in **KNIME Analytics Platform 5.9**. Python and Jupyter were used only to format the final SHAP visualization.

The dataset is synthetic, so this work should be understood as an academic machine learning benchmark rather than a clinically validated diagnostic system.

## Project overview

The analysis evaluates 11 classifiers under a common experimental framework, with sensitivity used as the primary model-selection metric. This choice reflects the cost of false negatives in a screening-oriented setting, while accuracy and ROC AUC provide complementary views of model performance.

The workflow includes:

- preprocessing of demographic, lifestyle, medical and cognitive features;
- a stratified 70/30 train-test split with a fixed random seed;
- class balancing by downsampling the majority class in the training data;
- z-score normalization based on the training partition;
- supervised feature selection;
- 10-fold cross-validation across 11 classifiers;
- hyperparameter tuning of the selected model;
- held-out test evaluation and SHAP-based interpretation.

## KNIME workflow

The visual workflow below contains the full analysis, including preprocessing, resampling, model comparison, tuning, evaluation and explainability.

![Complete KNIME workflow](assets/knime_workflow.svg)

The original, importable KNIME workflow is available at [`knime/alzheimer_classification_workflow.knwf`](knime/alzheimer_classification_workflow.knwf).

## Results

AdaBoost achieved the highest mean cross-validation sensitivity and was selected as the final model. On the held-out test set it reached **92.6% accuracy** and **0.920 ROC AUC**. Bagging produced the highest test accuracy and AUC, illustrating the trade-off between the primary selection criterion and overall discrimination.

| Classifier | CV sensitivity | Test accuracy | Test ROC AUC |
|---|---:|---:|---:|
| **AdaBoost** | **0.932** | 0.926 | 0.920 |
| Naive Bayes | 0.924 | 0.932 | 0.922 |
| Bayesian Network | 0.924 | 0.932 | 0.922 |
| Bagging | 0.921 | **0.936** | **0.925** |
| Tree-Augmented Naive Bayes | 0.920 | 0.930 | 0.920 |
| Decision Tree | 0.913 | 0.932 | 0.922 |
| Gradient Boosting | 0.911 | 0.921 | 0.915 |
| Random Forest | 0.884 | 0.932 | 0.920 |
| Multilayer Perceptron | 0.818 | 0.833 | 0.819 |
| Logistic Regression | 0.787 | 0.825 | 0.819 |
| Support Vector Machine | 0.679 | 0.732 | 0.720 |

![ROC curves for all evaluated classifiers](assets/roc_curves.png)

The tuned AdaBoost configuration increased mean cross-validation sensitivity to 0.953, but did not improve held-out sensitivity over the default model. The default configuration was therefore retained as the more stable final choice.

## Tools and technologies

| Technology | Role in the project |
|---|---|
| **KNIME Analytics Platform 5.9** | Primary environment for data preparation, resampling, feature selection, model training, cross-validation, tuning, evaluation and SHAP computation |
| **Python** | Auxiliary processing of the SHAP table exported from KNIME |
| **Jupyter Notebook** | Reproducible generation of the submitted SHAP figure |
| **pandas, NumPy, Matplotlib, Seaborn** | Data manipulation and visualization in the auxiliary notebook |

## Dataset

The analysis uses the public [Alzheimer's Disease Dataset](https://www.kaggle.com/datasets/rabieelkharoua/alzheimers-disease-dataset) by Rabie El Kharoua. It contains 2,149 synthetic patient records and 35 variables covering demographic characteristics, lifestyle factors, medical history, clinical measurements, cognitive assessments, symptoms and a binary diagnosis label.

The dataset is not redistributed in this repository. Download and placement instructions are provided in [`data/README.md`](data/README.md).

## Repository structure

```text
.
├── assets/
│   ├── knime_workflow.svg
│   └── roc_curves.png
├── data/
│   └── README.md
├── knime/
│   └── alzheimer_classification_workflow.knwf
├── notebooks/
│   └── shap_feature_importance.ipynb
├── report/
│   └── project_report.pdf
├── .gitattributes
├── .gitignore
├── README.md
└── requirements.txt
```

## Reproducing the analysis

### KNIME workflow

1. Download `alzheimers_disease_data.csv` from Kaggle and place it in the `data/` directory.
2. Open KNIME Analytics Platform 5.9 and import `knime/alzheimer_classification_workflow.knwf`.
3. Reconfigure the CSV Reader node to point to the downloaded dataset.
4. Reconfigure the CSV Writer nodes if you want to export the correlation matrix or SHAP table locally.
5. Install any missing KNIME extensions if prompted, then execute the workflow.

The submitted workflow is preserved as originally developed. Because KNIME stores file locations inside individual nodes, the reader and writer paths must be updated after importing it on another computer.

### Optional SHAP notebook

The notebook reproduces the formatting of the SHAP plot used in the project report. After exporting the SHAP table from KNIME as `data/shap_xai_table.csv`, run:

```bash
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook notebooks/shap_feature_importance.ipynb
```

## Scope and interpretation

- The data are synthetic and the results do not constitute clinical evidence or medical advice.
- The submitted SHAP visualization sums signed SHAP values across observations. It should therefore be interpreted as a net directional contribution; conventional global feature importance is generally based on mean absolute SHAP values to avoid cancellation between positive and negative effects.
- The original workflow, report and experimental results are preserved. The only portability adjustment in the notebook is the replacement of a local absolute file path with a relative repository path.

## Authors

Developed collaboratively by **Nicolò Bachiorri**, **Davide Francesco Caramia** and **Hervé Mottaran**. All three authors contributed throughout the project, including data preparation, workflow development, experimental design, model evaluation, interpretation and presentation.

Machine Learning Project for Data Science  
University of Milano-Bicocca · Academic Year 2025/2026

