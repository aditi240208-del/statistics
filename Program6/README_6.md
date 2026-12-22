# Lab Program 6: Sampling Distributions, Z-Tests & Confidence Intervals

A small Python notebook where I explore how we can say something meaningful about a huge population by looking at just a handful of samples. Everything is simulated with NumPy, so you can watch the theory actually play out instead of just reading formulas.

## What's in here

The notebook (`6_prog.ipynb`) walks through five ideas, one after another:

1. **Sampling distribution of the mean**: draw lots of samples of different sizes and see how the sample means behave.
2. **Standard Error (SE)**: compare the theoretical SE (`σ / √n`) with what the simulation actually gives.
3. **Confidence Intervals**: build 90%, 95% and 99% intervals around a sample mean and see how the width changes.
4. **One-sample Z-test for a mean**: test whether a sample's mean differs from a claimed population mean.
5. **Z-test for a proportion**: check whether an observed proportion differs from a hypothesised one.

These show up constantly in machine learning and data science: model evaluation, A/B testing, uncertainty estimation, and general data-driven decision making.

## How it works

**Population:** 100,000 values from a normal distribution with mean = 50 and standard deviation = 10 (seed fixed at 42 for reproducibility).

**Sampling distribution:** for n = 5, 10, 30, 50, 100, the code draws 3,000 random samples each time, takes their means, and compares the spread of those means to `σ / √n`. The two numbers line up closely, and SE shrinks as n grows.

**Confidence intervals:** one sample of size 100 is drawn, and intervals are built using z-values of 1.645 (90%), 1.960 (95%) and 2.576 (99%). Higher confidence means a wider interval.

**Z-test for a mean:**
- H0: μ = 50
- Sample: 50 values drawn from a distribution with true mean 52
- Test statistic: `Z = (x̄ − μ0) / (σ / √n)`
- Two-tailed p-value, decision at α = 0.05

**Z-test for a proportion:**
- n = 200, successes = 90, so p̂ = 0.45
- H0: p = 0.40
- Test statistic: `Z = (p̂ − p0) / √(p0(1 − p0) / n)`

## Plots

The last cell produces three side-by-side charts:

- Sampling distributions of the sample mean for n = 5, 10, 30 and 100 (they get narrower and more bell-shaped as n grows)
- The standard normal curve with the rejection region shaded and the computed Z marked
- Standard Error vs sample size (the classic `1/√n` curve)

## Getting started

You'll need Python 3 and these libraries:

```bash
pip install numpy matplotlib scipy
```

Then open the notebook in Jupyter or Google Colab and run the cells from top to bottom:

```bash
jupyter notebook 6_prog.ipynb
```

## Things to notice

- A bigger sample means a smaller standard error, but with diminishing returns. Going from 5 to 30 helps a lot; going from 100 to 200 helps much less.
- Even though the population is normal here, the same idea holds for non-normal data thanks to the Central Limit Theorem.
- Raising the confidence level always widens the interval. You trade precision for certainty.
- Because the data is random, your exact Z and p-values may differ slightly if you change or remove the seed.

## Notes and assumptions

- The Z-test assumes the population standard deviation (σ) is known, which is why it's fixed at 10 in the code. If σ were unknown and the sample small, a t-test would be the better choice.
- The proportion test assumes the sample is large enough for the normal approximation to hold.

## Tech used

Python · NumPy · Matplotlib · SciPy

---

Feel free to fork it, tweak the sample sizes or the true mean, and see how the results change. That's honestly the best way to get a feel for this stuff.
