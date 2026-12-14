# Credit Risk Classification: Cost-Sensitive Thresholds

An educational machine-learning project using the public [UCI Statlog German Credit dataset](https://archive.ics.uci.edu/dataset/144/statlog+german+credit+data), with 1,000 observations and 20 input features. It compares a logistic regression classifier at the default threshold and a threshold chosen to minimize assumed monetary cost.

## Approach

1. Load and encode the benchmark dataset.
2. Use a stratified 70/30 train/test split (random seed 42).
3. Fit logistic regression with numeric standardization and one-hot encoded categorical features.
4. Choose a threshold using training data and evaluate on the held-out test split.
5. Compare model predictions with "approve all" and "reject all" baseline strategies.

Illustrative cost assumptions: a false rejection costs 10% of the loan amount and a false approval costs 50%. These are educational assumptions, not estimated financial consequences.

## Reproduced results

The original code was rerun on December 14, 2026 using Python 3.12.16 and scikit-learn 1.8.0. All code cells completed. On the 300-record test split:

| Metric | Default threshold 0.50 | Cost-based threshold 0.15 |
| --- | ---: | ---: |
| Recall | 0.522 | 0.889 |
| Precision | 0.671 | 0.426 |
| F1 | 0.588 | 0.576 |
| ROC-AUC | 0.801 | 0.801 |
| Assumed loss (DM) | 92,505.7 | 57,896.0 |

![Assumed loss and precision-recall tradeoff](results/threshold_comparison.svg)

The lower threshold reduces assumed loss by 71.2% compared to approving everyone (201,249.5 DM), while increasing false rejections. Lower cost under these assumptions does not necessarily mean a better or fairer credit policy.

## Limitations

This historical benchmark includes demographic features such as age, personal status/sex and foreign-worker status. Fairness, regulatory requirements, external validity, and economic assumptions have not been independently evaluated. This project is not suitable for real lending decisions.
## Getting started

Install Python 3 and Jupyter. From the repository root:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook
```

On Windows, activate the environment using `.venv\Scripts\activate`.

Open `credit_risk_analysis.ipynb`. It downloads the dataset from UCI when absent. The raw dataset is not committed; the `results/` folder contains only aggregate evaluation tables and a comparison chart from the verified run.
