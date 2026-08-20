# Spaceship Titanic — ML Classification

A machine learning project based on the Kaggle **Spaceship Titanic** dataset. The notebook explores the data, handles missing values, encodes categorical features, scales numerical features, trains multiple classifiers, and evaluates model performance.

## Models Explored
- Logistic Regression
- Support Vector Classifier (SVC)
- XGBoost Classifier

## Dataset
`spaceship_titanic.csv` contains the provided training dataset with 8,693 rows and 14 columns, including the `Transported` target.

## Tech Stack
Python • Pandas • NumPy • Seaborn • Matplotlib • Scikit-learn • XGBoost

## Setup
```bash
python -m venv .venv
# Windows
.venv\\Scripts\\activate
# macOS/Linux
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook "Spaceship Titanic Project.ipynb"
```

## Project Structure
```text
spaceship-titanic/
├── Spaceship Titanic Project.ipynb
├── spaceship_titanic.csv
├── requirements.txt
├── .gitignore
└── README.md
```

## Learning Outcomes
This project demonstrates practical classification workflows: data quality checks, imputation, categorical encoding, feature preparation, model comparison, and evaluation.
