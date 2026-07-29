# Credit Card Fraud Detection

A machine-learning case study comparing classification and resampling strategies for highly imbalanced credit-card transaction data.

## Questions explored

- How does severe class imbalance affect model evaluation?
- How do repeated and stratified cross-validation compare?
- What changes when the minority class is resampled?
- Which features contribute most strongly to the selected model?

## Approach

1. Explore transaction features and the target distribution.
2. Split the data into training and test sets.
3. Compare logistic regression, k-nearest neighbors, decision trees, random forests, support-vector machines, AdaBoost, and XGBoost.
4. Evaluate repeated and stratified cross-validation.
5. Compare random oversampling, SMOTE, and ADASYN.
6. Tune the strongest candidate and inspect feature importance.

## Tools

Python, Pandas, NumPy, scikit-learn, imbalanced-learn, XGBoost, Matplotlib, Seaborn, SciPy, and Statsmodels.

## Repository contents

- [Analysis notebook](notebooks/Credit_Card_Fraud_Detection.ipynb)
- [Python requirements](requirements.txt)

## Run locally

```bash
git clone https://github.com/AyushUprety/Fraud-Buster.git
cd Fraud-Buster
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook notebooks/Credit_Card_Fraud_Detection.ipynb
```

On Windows PowerShell, activate the environment with `.venv\Scripts\Activate.ps1`.

## Data and reproducibility

The notebook was originally developed in Google Colab and references a Drive-mounted dataset that is not included in this repository. To reproduce the analysis, provide a compatible credit-card fraud dataset and update the notebook's input path. Results will vary with the data and split.

## Limitations

Accuracy alone is not a reliable metric for rare-event detection. A production fraud system would require threshold selection tied to business costs, leakage checks, temporal validation, calibration, monitoring, and human review.
