# Correlation Analysis & Lines of Regression

This notebook is about understanding how two variables are related and how one variable can be used to estimate another. It covers **Pearson correlation, Spearman rank correlation, and linear regression lines** using Python.

The examples are kept practical: one looks at the relationship between study hours and exam marks, while another compares rankings given by two judges.

## What’s Covered?

### 1. Pearson Correlation

Pearson's correlation coefficient measures the strength and direction of a linear relationship between two numerical variables.

The notebook uses a sample dataset of **study hours and exam marks**:

- Study hours: 2 to 12 hours
- Exam marks: values ranging from 45 to 92

The correlation coefficient is calculated manually using its formula and then checked using `scipy.stats.pearsonr()`. The SciPy calculation also returns a p-value.

### 2. Regression Lines

The notebook calculates the regression coefficients for both directions:

- **Regression of Y on X:** estimates exam marks from study hours.
- **Regression of X on Y:** estimates study hours from exam marks.

It then forms the two regression equations and checks the relationship between the slopes and the square of the Pearson correlation coefficient.

### 3. Prediction

A simple prediction is made using the regression line of Y on X. In the example, the notebook estimates the exam marks for a student who studies for **7.5 hours**.

### 4. Spearman Rank Correlation

Spearman's rank correlation measures how closely two sets of rankings agree. Unlike Pearson correlation, it works with ranks and can describe a monotonic relationship.

The notebook compares rankings from **Judge A and Judge B**. It calculates Spearman's coefficient manually using the rank-difference formula and verifies the result with `scipy.stats.spearmanr()`.

## Visualisations

The notebook creates three plots:

1. **Regression lines:** shows the data points, both regression lines, and their intersection at the mean values.
2. **Residual plot:** shows the difference between actual and fitted marks, helping to inspect the regression fit.
3. **Spearman rank plot:** compares the two judges' rankings against a reference line representing perfect agreement.

## Tools and Libraries

This notebook is written in Python and uses:

- **NumPy** — for arrays, averages, and numerical calculations.
- **Matplotlib** — for plotting and visualising the results.
- **SciPy** — for Pearson and Spearman correlation calculations.
- **Statsmodels** — imported in the notebook for statistical modelling.

## Getting Started

### Requirements

Make sure Python and Jupyter Notebook (or JupyterLab) are installed.

Install the libraries using:

```bash
pip install numpy matplotlib scipy statsmodels notebook
```

### Run the notebook

1. Download or clone this repository.
2. Open a terminal in the project folder.
3. Start Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

4. Open `5_prog.ipynb`.
5. Run the cells in order to view the calculations, predictions, and graphs.

## Project File

| File | Description |
|---|---|
| `5_prog.ipynb` | Jupyter Notebook containing the correlation calculations, regression equations, prediction example, and visualisations. |

## A Note About the Results

The notebook calculates Pearson and Spearman correlation in two ways: manually and with SciPy. This makes it easier to compare the formula-based approach with the library output. The data used in the examples is included directly in the notebook.

---

This lab exercise provides a practical introduction to correlation and regression, and shows how Python can be used to analyse relationships between variables.
