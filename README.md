# A/B Testing Project — Statistical Foundations

A step-by-step statistical analysis of a two-variant A/B test,
written from the perspective of someone with a physics background.
The notebook derives every quantity by hand (standard error, Z-score,
p-value, confidence interval) before verifying it with Python.

## Business Question

Does changing the "Buy Now" button from blue (Control) to red (Treatment)
on an e-commerce checkout page significantly increase the purchase
conversion rate?

## Key Results

| Metric | Value |
|--------|-------|
| Control conversion rate | 10.00% (100 / 1,000) |
| Treatment conversion rate | 12.50% (125 / 1,000) |
| Observed lift | +2.50 percentage points |
| 1σ uncertainty (standard error) | 1.41 pp |
| Z-score (signal-to-noise) | **1.77σ** |
| p-value (two-tailed) | **0.0768** |
| 95% confidence interval on lift | **[-0.27%, +5.27%]** |

**Conclusion: Not statistically significant.** The observed lift is only
1.77σ from zero — below the 1.96σ (α = 0.05) business threshold. The 95%
confidence interval crosses zero, so we cannot reject the null hypothesis.
More data would be required to detect a real effect of this size.

## Tech Stack

- **Python** — NumPy, SciPy, statsmodels
- **Jupyter Notebook** — analysis and documentation
- **Statistics** — two-proportion Z-test, pooled and unpooled standard errors

## How to Reproduce

```bash
pip install -r requirements.txt
jupyter notebook notebooks/01_ab_test_math.ipynb
```

## Notebook Structure

`notebooks/01_ab_test_math.ipynb` walks through:

1. Defining the experiment variables
2. Standard error — pooled (for the Z-test) vs unpooled (for the CI)
3. Observed lift and Z-score (signal-to-noise ratio)
4. P-value and the decision rule at α = 0.05
5. 95% confidence interval and its interpretation

## Project Structure

```
ab-testing-Project/
├── README.md
├── .gitignore
├── requirements.txt
├── notebooks/
│   └── 01_ab_test_math.ipynb
└── src/
    └── __init__.py
```