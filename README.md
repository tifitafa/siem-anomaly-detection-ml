# siem-anomaly-detection-ml
Machine learning pipeline comparing Logistic LASSO Regression and Random Forest on imbalanced SIEM network telemetry to balance early threat detection against Tier-1 SOC alert fatigue.
# SIEM Network Anomaly Detection & Alert Fatigue Modeling

A supervised machine learning study evaluating **Logistic LASSO Regression** and **Random Forest** classifiers on severely imbalanced SIEM network telemetry (`<1%` malicious events) to optimize early cyber-incident detection without overwhelming Tier-1 SOC analysts.

## Repository Contents
- `SIEM_Anomaly_Detection_Report.pdf` — Full comparative evaluation, hyperparameter tuning results (5-fold CV x 2 repeats), confusion matrix, and SOC deployment recommendation
- `EDA_Data_Cleaning_Summary.pdf` — Exploratory data analysis and remediation of SIEM telemetry artifacts (`-1.0` corrupted payload sizes, invalid IPv6 flags, missing response sizes)

---

## Key Findings & SOC Trade-Off Analysis

In production Security Operations Centers, relying on raw accuracy is dangerous: because benign traffic makes up `>99%` of network logs, a naive classifier predicting "benign" for everything achieves `99%+` accuracy while missing every single attack.

### Standardized Model Comparison (Test Set)

| Model Configuration | Optimal Hyperparameters | Accuracy | Sensitivity (Recall) | Precision | F1-Score |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **LASSO (Unbalanced)** | `C = 0.4642` | `0.9993` | `0.9350` | `0.9470` | `0.9410` |
| **LASSO (Balanced)** | `C = 0.0215` | `0.9938` | `0.9846` | `0.4790` | `0.6445` |
| **Random Forest (Unbalanced)** | `n_estimators = 50, max_features = None` | `0.9992` | `0.9431` | `0.9208` | `0.9318` |
| **Random Forest (Balanced — Recommended)** | `n_estimators = 100, max_features = sqrt` | `0.9977` | **`1.0000`** | `0.7100` | `0.8304` |

### Why Balanced Random Forest Wins for Tier-1 SOC Triage
- **Zero False Negatives (`1.0000` Sensitivity):** Caught **2,600 / 2,600** malicious network events on the test set (`0` missed intrusions).
- **Manageable Alert Fatigue (`0.7100` Precision):** Produced `1,062` false positives across `455,422` benign flows (`0.23%` false positive rate)—far cleaner than Balanced LASSO (`0.4790` precision), making it viable for real-time SIEM alerting where missing an initial intrusion carries catastrophic lateral-movement risk.

---

## Data Engineering Pipeline
1. **Anomaly Sanitization:** Masked impossible negative byte values (`Assembled Payload Size = -1.0` SIEM capture errors) and malformed categorical flags (`-` in `IPV6 Traffic`) as `NaN` to prevent metric distortion.
2. **Class Imbalance Handling:** Benchmarked raw imbalanced distributions against bootstrap-upsampled minority training sets paired with `StandardScaler` feature normalization.
3. **Cross-Validated Tuning:** Evaluated 10 regularization penalties (`C`) for LASSO and `n_estimators` / `max_features` grids for Random Forest using repeated 5-fold cross-validation.
