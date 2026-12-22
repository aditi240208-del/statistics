# Lab 7 – Statistical Hypothesis Testing

## Overview
This notebook demonstrates common statistical hypothesis tests using Python. It works with sample datasets defined directly in the notebook and visualizes selected results.

## Objectives
- Perform one-sample, independent two-sample, and paired t-tests.
- Apply chi-square goodness-of-fit and chi-square test-of-independence tests.
- Interpret test statistics and p-values using a significance level of 0.05.
- Visualize t-distributions, paired measurements, and observed versus expected frequencies.

## Experiments Included

1. **One-Sample t-Test** – Compares a sample of scores with a hypothesized population mean of 70.
2. **Two-Sample t-Test** – Compares the means of two independent groups using an equal-variance independent t-test.
3. **Paired t-Test** – Compares before-and-after measurements for the same observations. The notebook reports a one-tailed p-value by dividing the paired-test p-value by two.
4. **Chi-Square Goodness-of-Fit Test** – Compares observed dice-roll frequencies with equal expected frequencies.
5. **Chi-Square Test of Independence** – Examines the association represented by a 2×2 vaccine/infection contingency table and calculates Cramér's V.
6. **Visualizations** – Plots normal and t-distribution curves, paired before-and-after measurements, and observed versus expected dice frequencies.

## Requirements
- Python 3
- NumPy
- SciPy
- Matplotlib
- Pandas (imported in the notebook)

Install the dependencies with:

```bash
pip install numpy scipy matplotlib pandas
```

## How to Run
1. Open `lab7.ipynb` in Jupyter Notebook, JupyterLab, or Google Colab.
2. Make sure the required packages are installed.
3. Run all cells from top to bottom.
4. Review the printed test statistics, p-values, decisions, and plots.

## Decision Rule
The notebook uses a significance level of **α = 0.05**:
- If `p < 0.05`, it prints **REJECT H0**.
- Otherwise, it prints **FAIL TO REJECT H0**.

## Data
All sample values and frequency tables are embedded in the notebook. No external dataset is required.

## File
- `lab7.ipynb` – Python implementation of the hypothesis tests and visualizations.
