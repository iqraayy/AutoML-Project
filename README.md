# AutoML for Network Intrusion Detection

## Project Overview

This project implements Automated Machine Learning (AutoML) for network intrusion detection, focusing on efficient hyperparameter optimization, model explainability, and adversarial robustness.

The project uses a Histogram-based Gradient Boosting Classifier to classify network traffic and evaluate different model optimization strategies.

## Key Features

- Network traffic classification and data preprocessing.
- Random hyperparameter search.
- Full-budget hyperparameter optimization.
- Successive halving for computational efficiency.
- Model performance and execution time comparison.
- Permutation-based feature importance analysis.
- Projected Gradient Descent (PGD) robustness evaluation.
- Adversarial training and adaptive attack evaluation.
- Automated export of trained models, results, and visualizations.

## Methodology

1. Dataset loading and preprocessing.
2. Training, validation, and testing data splitting.
3. Baseline model training.
4. Full-budget hyperparameter optimization.
5. Successive halving optimization.
6. Model performance evaluation.
7. Feature importance analysis.
8. Adversarial robustness evaluation and retraining.

## Technologies Used

- Python
- NumPy
- Pandas
- Scikit-learn
- Matplotlib
- Joblib
- Jupyter Notebook
- Google Colab

## Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1-score
- Computational cost
- Search and training time

## Dataset

The project uses the `cic_0.01km.csv` network traffic dataset obtained from the following research repository:

[AutoML and Adversarial Attack Defense for Zero-Touch Network Security](https://github.com/Western-OC2-Lab/AutoML-and-Adversarial-Attack-Defense-for-Zero-Touch-Network-Security)

## How to Run

1. Download `AutoML_Intrusion_Detection.ipynb`.
2. Open the notebook in Google Colab.
3. Install the required dependencies using the notebook.
4. Execute the cells in sequence.
5. Review the generated results and visualizations.

## Project Objectives

- Explore automated hyperparameter optimization.
- Reduce computational costs during model selection.
- Improve model interpretability.
- Investigate model robustness against adversarial perturbations.

## Application Areas

- Network Security
- Cybersecurity
- Automated Machine Learning
- Intrusion Detection Systems
- Explainable AI
- Adversarial Machine Learning
