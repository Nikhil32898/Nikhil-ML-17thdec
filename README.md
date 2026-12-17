# Diabetes Risk Classification: Random Forest and XGBoost

Two Jupyter notebooks, one co-written with ChatGPT and one with Claude, that clean a messy diabetes screening dataset of 776 patient records, train a Random Forest and an XGBoost classifier, tune them, and evaluate them on two train/test split fractions for the Herts module 7PAM2002 Machine Learning and Neural Networks.

## What's in the repo

| File | Purpose |
|---|---|
| `25031157_chatgpt.ipynb` | ChatGPT-built classifier pipeline |
| `25031157_claude.ipynb` | Claude-built classifier pipeline |
| `MLNN_assignment_data_2026A.xlsx` | The dataset |
| `requirements.txt` | Python dependencies |

## What the code does

1. **Loads** the Excel file and renames the columns to short snake-case labels.
2. **Cleans** the data by parsing unit tags (mg/dL, mmHg, kg/m2), comma decimals, quoted numerics and sentinel codes (-999, "zero"), and normalises ten outcome-label variants into a binary target, so all 776 rows are retained.
3. **Explores** the data with three plots: class balance, feature distributions by outcome, and a correlation matrix.
4. **Trains** Random Forest and XGBoost inside a scikit-learn Pipeline (imputer, model) so MICE imputation is fitted on training folds only, which prevents data leakage.
5. **Tunes** both models with RandomizedSearchCV (100 configurations) and 5-fold stratified cross-validation, scored on F1 macro, and reports results across the 85/15 and 65/35 train/test split fractions.
6. **Evaluates** with confusion matrices, ROC and precision-recall curves, split sensitivity, a Youden-tuned decision threshold, XGBoost early-stopping loss curves, a learning curve, permutation importance, calibration, and a bootstrap 95% confidence interval on ROC-AUC.

## How to run

### Google Colab

Open either notebook in Colab, upload `MLNN_assignment_data_2026A.xlsx` into the session, then choose Runtime > Run all. Takes 5 to 8 minutes end to end; the first cell installs any missing package.

### Local

```bash
pip install -r requirements.txt
jupyter notebook
```

Place `MLNN_assignment_data_2026A.xlsx` next to the notebooks and run each notebook top to bottom.

## Reproducibility

Random seeds are fixed at 83 in both notebooks and every split is stratified on the outcome label, so running either notebook top to bottom in the same software environment produces the same numbers reported in the accompanying write up. Both notebooks are committed with their outputs, so every figure is visible on GitHub without running anything. Different scikit-learn or XGBoost versions can shift the randomised search by a few thousandths; the committed outputs are from a Google Colab run.
