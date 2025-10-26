# Machine Learning Course (My Learning Path)

This repository is my step-by-step practice of core Machine Learning topics, from basics to more advanced models.

## Folder Guide

01_data_preprocessing  
- Handling missing data  
- Encoding categorical variables  
- Feature scaling  
- Train/test split

02_linear_regression  
- Simple and multiple linear regression  
- Interpreting coefficients  
- R² score

03_logistic_regression  
- Binary classification  
- Sigmoid function  
- Confusion matrix

04_decision_trees  
- Splitting criteria (Gini/Entropy)  
- Overfitting and pruning

05_random_forest  
- Ensemble of trees  
- Feature importance

06_svm  
- Linear vs non-linear separation  
- Kernels

07_clustering  
- K-Means  
- Choosing k

08_dimensionality_reduction  
- PCA basics  
- Keeping most variance

09_model_evaluation  
- Accuracy, precision, recall, F1  
- Cross-validation

10_neural_networks  
- Basic ANN  
- Forward pass / backprop idea

## How to Run This Repo

1. Create a virtual environment:
   `python -m venv env`

2. Activate it:
   - Windows: `env\Scripts\activate`
   - Mac/Linux: `source env/bin/activate`

3. Install packages:
   `pip install -r requirements.txt`

4. Run any lesson script, e.g.:
   `python 01_data_preprocessing/main.py`
