# Credit Card Fraud Detection

A Machine Learning project that detects fraudulent credit card transactions using supervised learning techniques. The goal is to accurately classify transactions as legitimate or fraudulent while handling the highly imbalanced nature of fraud datasets.

## Features

- Data preprocessing and cleaning
- Handling missing values
- Feature engineering
- Class imbalance handling
- Model training and evaluation
- Performance metrics:
  - Accuracy
  - Precision
  - Recall
  - F1 Score
  - ROC-AUC
- Confusion Matrix visualization
- Fraud prediction on unseen data

## Dataset

This project uses the IEEE-CIS Fraud Detection dataset from Kaggle.

> **Note:** The dataset is not included in this repository because it exceeds GitHub's file size limit.

Download it from:
https://www.kaggle.com/competitions/ieee-fraud-detection

Place the following files inside the project directory:

```
train_transaction.csv
train_identity.csv
test_transaction.csv
test_identity.csv
```

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- Matplotlib
- Seaborn

## Installation

Clone the repository:

```bash
git clone https://github.com/yashmendiratta760/credit-card-fraud-detection.git

cd credit-card-fraud-detection
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate it:

Linux/macOS

```bash
source venv/bin/activate
```

Windows

```bash
venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

## Running the Project

Run the lab:

```bash
jupyter lab
```


## Model Evaluation

The model is evaluated using:

- Accuracy
- Precision
- Recall
- F1 Score
- ROC-AUC Score
- Confusion Matrix

Since fraud detection datasets are highly imbalanced, Recall, Precision, and ROC-AUC are considered more informative than Accuracy.

## Future Improvements

- Hyperparameter tuning
- Ensemble learning
- Explainable AI (SHAP/LIME)
- Deep Learning models
- Real-time fraud detection API
- Model deployment using FastAPI or Flask

## License

This project is licensed under the MIT License.
