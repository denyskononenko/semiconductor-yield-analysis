# Semiconductor Yield Analysis Toolkit

A Python-based analysis pipeline for semiconductor manufacturing data (UCI SECOM dataset) demonstrating automated data preprocessing, statistical testing, correlation analysis, yield analysis, and report generation.

## Project Structure

```
semiconductor-yield-analysis/
├── data/
│   └── uci-secom.csv              # SECOM dataset (590 process features + pass/fail)
├── notebooks/
│   ├── 01_data_preview.ipynb       # Data loading, profiling & quality assessment
│   ├── 02_stat_analysis.ipynb      # Hypothesis testing, ANOVA & correlation analysis
│   ├── 03_yield_analysis.ipynb     # Yield trends, Pareto charts & SPC
│   └── 04_report_generation.ipynb  # Automated HTML/PDF report
├── src/
│   └── __init__.py
├── reports/
│   └── templates/
├── environment.yml
└── README.md
```

## Dataset

**SECOM Dataset** — real semiconductor manufacturing data from the UCI Machine Learning Repository:
- **1,567 samples** from a semiconductor fabrication process
- **590 process/sensor features** (anonymised)
- **Binary outcome**: Pass (−1) / Fail (1)
- Significant class imbalance (~6.6 % fail rate)
- Substantial missingness in several features

## Analyses

| Notebook | Key Techniques |
|----------|---------------|
| 01 — Data Preview | Missing-value heatmap, distributional summaries, class balance |
| 02 — Statistical Analysis | Welch's t-tests, Mann–Whitney U, ANOVA, FDR correction, correlation matrix |
| 03 — Yield Analysis | Yield trending, Pareto analysis, control charts (SPC), feature importance |
| 04 — Report Generation | Jinja2 templated HTML/PDF automated reporting |

## Setup

```bash
conda env create -f environment.yml
conda activate semiconductor-env
```
