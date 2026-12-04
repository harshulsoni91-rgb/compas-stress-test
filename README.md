# Recidivism Risk Model Stress Test

CSET485 Assignment 1 | Harshul Soni | S24CSEU2632 | `random_state = 632`

A stress test of a COMPAS-style recidivism risk model, using the ProPublica two-year dataset. The project builds two light models (OLS and unregularised logistic regression) and then probes them for subgroup reversals, omitted-variable bias, confident failures and fairness trade-offs.

## Files

| File | Description |
|---|---|
| `S24CSEU2632Assignment.ipynb` | Full analysis notebook (run top to bottom) |
| `compas-scores-two-years.csv` | ProPublica COMPAS two-year dataset (input) |
| `S24CSEU2632_AssignmentAIS.pdf` | Written report with tables, figures and answers |

Running the notebook also produces `fig1.png`, `fig2.png` and `results.json`.

## What the notebook does

1. **Preprocessing:** ProPublica filters (7,214 raw rows down to 6,172), categorical encoding, 99th-percentile caps on count variables, standardisation, 70/30 split.
2. **Part 1:** Model A (OLS on `decile_score`) vs Model B (logistic regression on two-year recidivism), compared at a median cut and a 0.5 cut.
3. **2.1 Subgroup analysis:** the same logistic model split by sex. The race coefficient reverses sign between men and women.
4. **2.2 Omitted-variable bias:** drop `age` and watch the other coefficients shift.
5. **2.3 Adversarial subset:** confident wrong predictions (P ≥ 0.75 but no reoffence, or P ≤ 0.25 but reoffended).
6. **2.4 Fairness sweep:** demographic parity, equalized odds and predictive parity across thresholds, African-American vs Caucasian.

## Key results

- The two thresholding rules disagree on 12.31% of test people, yet the models' rankings correlate at 0.961.
- `race_AA` is +0.059 pooled, but +0.150 for men and −0.316 for women (p = 0.004 for the difference).
- Dropping `age` raises `race_AA` by 351%, showing how a missing variable can distort a model.
- 5.24% of test predictions are confident errors.
- No threshold satisfies demographic parity, equalized odds and predictive parity at once.

## Run it

```bash
pip install numpy pandas scipy scikit-learn matplotlib jupyter
jupyter notebook S24CSEU2632Assignment.ipynb
```

Keep `compas-scores-two-years.csv` in the same folder as the notebook.

## Data source

ProPublica, *Machine Bias* COMPAS analysis (two-year recidivism file).
