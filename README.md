# Credit Card Fraud Detection

A machine-learning project that explores credit-card transaction data and compares classification approaches for identifying potentially fraudulent transactions.

## Project workflow

1. Load and inspect the transaction dataset.
2. Explore class distribution and transaction amounts.
3. Split the data into stratified training and test sets.
4. Scale `Amount` and `Time` using `RobustScaler`.
5. Address class imbalance in the training data with SMOTE.
6. Train and evaluate Logistic Regression, Random Forest, XGBoost, and a neural network (TensorFlow/Keras).
7. Compare Precision, Recall, F1-score, PR-AUC, and Precision-Recall curves; inspect feature importance and threshold effects.

## Technology

- Python, Jupyter Notebook
- pandas, NumPy
- Matplotlib, Seaborn
- scikit-learn, imbalanced-learn (SMOTE)
- XGBoost
- TensorFlow / Keras

## Repository structure

```text
Credit-Card-Fraud-Detection/
├── data/                 # Place the dataset here; dataset is not included
├── docs/                 # Project documentation (add your documents here)
├── notebooks/
│   └── credit_card_fraud_detection.ipynb
├── requirements.txt
└── README.md
```

## Dataset setup

The notebook expects a file named `creditcard.csv` inside `data/`. The dataset is intentionally not included in this repository. Obtain it from the dataset provider and place it at:

```text
data/creditcard.csv
```

Do not commit private, licensed, or sensitive data. If you use a public dataset, include its source and license/usage terms in this section before publishing.

## Setup

Python 3.10–3.11 is recommended for the listed TensorFlow dependency. From the repository root:

```bash
python -m venv .venv
```

Activate the environment:

**Windows PowerShell**
```powershell
.venv\Scripts\Activate.ps1
```

**macOS / Linux**
```bash
source .venv/bin/activate
```

Install dependencies:

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

Open `notebooks/credit_card_fraud_detection.ipynb` in VS Code (with the Python and Jupyter extensions) and select the `.venv` kernel. Run the cells from top to bottom after adding the dataset.

## Notes

- SMOTE is applied to the training set only; the test set remains unchanged.
- Fraud detection is an imbalanced classification problem. Accuracy alone is not a sufficient evaluation metric; review Precision, Recall, F1-score, and PR-AUC.
- Results depend on the dataset version, environment, and model configuration.

## Documentation

Add your project report, diagrams, or presentation to `docs/` and link them here when available.
