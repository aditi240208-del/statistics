# Curve Fitting Using the Method of Least Squares

This notebook explores how different mathematical curves can be fitted to data using the **Method of Least Squares**. It covers four common types of curve fitting — linear, quadratic, exponential, and power — and uses Python to calculate the fitted equations and check how well they represent the data.

The idea is to see how mathematical models can help describe patterns in a dataset, rather than relying only on visual estimates.

## What’s Covered?

### 1. Linear Curve Fitting
A linear model represents a straight-line relationship between two variables:

`y = ax + b`

The notebook creates a sample dataset with some random variation and calculates the best-fit line using the normal equations. It then calculates the coefficient of determination (R²) to evaluate the fit.

### 2. Quadratic Curve Fitting
A quadratic model is useful when the data follows a curved, parabolic pattern:

`y = ax² + bx + c`

The notebook generates sample quadratic data and uses NumPy's `polyfit()` function to estimate the coefficients. The fitted equation and its R² value are displayed.

### 3. Exponential Curve Fitting
An exponential model describes data that increases or decreases at a rate related to its current value:

`y = a × e^(bx)`

The notebook transforms the equation using logarithms so that the parameters can be estimated with a linear fitting approach. It then calculates the fitted values and R².

### 4. Power Curve Fitting
A power model represents relationships of the form:

`y = a × x^b`

Here, the notebook uses logarithms to transform the equation, fits the transformed data, and converts the estimated coefficients back into the power equation.

## Visualisation and Goodness of Fit

The notebook displays all four fitted curves in a single 2 × 2 plot. Each graph shows the generated data points and the corresponding fitted curve.

It also uses the **coefficient of determination (R²)** as a measure of goodness of fit. In general, an R² value closer to 1 indicates that the fitted model explains a larger proportion of the variation in the data.

For the linear fit, the graph also shows the difference between each observed data point and its fitted value.

## Tools and Libraries

The notebook is written in Python and uses:

- **NumPy** — for generating data, numerical calculations, and fitting polynomial curves.
- **Matplotlib** — for plotting the data and fitted curves.

## Getting Started

### Requirements

Make sure Python and Jupyter Notebook (or JupyterLab) are installed.

Install the required libraries using:

```bash
pip install numpy matplotlib notebook
```

### Run the notebook

1. Download or clone this repository.
2. Open a terminal in the project folder.
3. Start Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

4. Open `4_prog.ipynb`.
5. Run the cells in order to see the calculations, fitted equations, R² values, and graphs.

## Project File

| File | Description |
|---|---|
| `4_prog.ipynb` | Jupyter Notebook containing the sample datasets, curve-fitting calculations, R² evaluation, and visualisations. |

## A Note About the Data

The notebook generates sample datasets using mathematical expressions and adds random noise to make the data more realistic. A NumPy random seed (`42`) is set so that the generated values are reproducible when the notebook is run in the same order.

---

This lab exercise is a practical introduction to curve fitting and the Method of Least Squares, showing how different models can be applied to data and compared using Python.
