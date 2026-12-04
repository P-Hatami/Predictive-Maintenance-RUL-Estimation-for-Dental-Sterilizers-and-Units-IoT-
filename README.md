# Predictive Maintenance & RUL Estimation for Dental Sterilizers and Units (IoT)

[![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)](https://www.python.org/)
[![Scikit-Learn](https://img.shields.io/badge/ML-LightGBM%20%7C%20Lifelines-orange.svg)]()
[![Domain](https://img.shields.io/badge/Domain-Industrial_IoT-teal.svg)]()

## Overview
Unplanned downtime of dental autoclaves (sterilizers) or treatment units directly halts clinical operations. Modern connected dental devices stream continuous telemetry—pressure curves, chamber temperatures, vacuum pump current, and cycle counts.

This project builds a **Predictive Maintenance (PdM)** pipeline to detect early mechanical degradation and estimate **Remaining Useful Life (RUL)** before critical component failure occurs.

## Key Engineering & Mathematical Highlights
- **Time-Series Feature Engineering:** Extracts rolling statistics, exponential moving averages, cycle-to-cycle drift, and frequency-domain features via **Fast Fourier Transform (FFT)**.
- **Anomaly Detection:** Unsupervised baseline using **Isolation Forest** and **LSTM Autoencoders** to flag abnormal sterilization cycles without requiring labeled failure events.
- **Survival Analysis & RUL Modeling:** Combines **Weibull / Cox Proportional Hazards** models (`lifelines`) for probabilistic failure-time curves with **LightGBM** regressors for point RUL estimation.
- **Alerting Calibration:** Optimizes decision thresholds using an asymmetric cost matrix (weighing false-alarm technician visits against unplanned clinic downtime).

## Dataset
- **Benchmark Data:** [NASA C-MAPSS](https://data.nasa.gov/) / [AI4I 2020 Predictive Maintenance Dataset](https://archive.ics.uci.edu/ml/datasets/AI4I+2020+Predictive+Maintenance+Dataset) adapted and simulated to mirror autoclave vacuum/heating duty cycles.

## Evaluation Metrics
- **RUL Accuracy:** Root Mean Squared Error (**RMSE**) and Asymmetric Scoring Function (penalizing late failure predictions more heavily than early ones).
- **Survival Discrimination:** Concordance Index (**C-index**) and Brier Score.
- **Operational Impact:** Estimated downtime reduction (%) and False Positive Alert Rate.

## Repository Structure
```text
├── data/               # Raw telemetry ingestion and cycle segmentation
├── features/           # Rolling stats, FFT, and degradation trend extractors
├── models/             # Anomaly detection, Survival Analysis, and LightGBM RUL
├── evaluation/         # Asymmetric cost-matrix and C-index benchmarks
└── notebooks/          # Degradation curve visualization and SHAP explainability
Roadmap
[ ] Build multivariate telemetry preprocessing and cycle-level feature pipeline

[ ] Train unsupervised anomaly detector for early drift flagging

[ ] Implement Weibull/Cox survival models and LightGBM RUL baseline

[ ] Add SHAP feature attribution to identify top failure drivers

[ ] Package real-time scoring API for simulated IoT telemetry streams
