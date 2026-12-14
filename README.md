# PQC-LeakageLab

**A Synthetic-Data Prototype for Side-Channel Leakage Detection and Classification**

PQC-LeakageLab is an open-source, reproducible simulation prototype for validating side-channel analysis (SCA) pipelines before moving to physical hardware measurements. It generates synthetic two-class trace datasets with a controlled, localized leakage interval, detects leakage using sample-wise Welch's t-tests with Bonferroni correction, and benchmarks class separability with Logistic Regression.

## Overview

- **Synthetic Dataset:** 1,000 traces (500 Class 0, 500 Class 1), 200 time samples per trace ($t \in [0, 1]$), Gaussian noise ($\sigma = 1.0$), and a localized Gaussian leakage feature around $t = 0.48$ ($\lambda = 0.35$, seed `42`).
- **Statistical Detection:** Sample-wise Welch's two-sample t-test with Bonferroni correction ($\alpha = 0.05 \implies \alpha_{\text{corr}} = 2.5 \times 10^{-4}$).
- **ML Baseline:** 75/25 stratified train-test split with `StandardScaler` + `LogisticRegression(max_iter=2000)`.

## Key Results

| Metric | Value |
| :--- | :--- |
| Total Traces (Class 0 / Class 1) | 1,000 (500 / 500) |
| Samples per Trace | 200 |
| Corrected p-value Threshold | `2.500e-04` |
| Significant Samples Detected | 8 (around $t = 0.48$) |
| Test Accuracy | 0.604 (60.4%) |
| Balanced Accuracy | 0.604 (60.4%) |

## Repository Contents

- `A_Synthetic_Data_Prototype_for_Side_Channel_Leakage_Detection_and_Classification (1).pdf` — Research paper
- `synthetic_traces.csv` — Generated synthetic trace dataset
- `leakage_statistics.csv` — Sample-wise Welch's t-test statistics and p-values
- `summary_report.txt` — Statistical summary, confusion matrix, and classification report
- `mean_traces.png` — Mean synthetic traces ($\pm 1$ standard deviation)
- `welch_ttest.png` — Welch's t-test $-\log_{10}(p)$ plot with Bonferroni threshold

## Interpretation Caution

These results come from simulated, time-aligned data with a deliberately injected class-dependent signal. They do not evaluate physical leakage from real Post-Quantum Cryptography (PQC) hardware (such as ML-KEM or Dilithium), and classifier accuracy is not a direct physical leakage metric.

## Author

**Kuldeep Singh Yadav**  
Department of Engineering Science, ABV-IIITM Gwalior (M.P.), India  
Email: `msds2026019@iiitm.ac.in`
