# Credit Card Fraud Analytics — Exploratory Data Analysis

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10%2B-blue?logo=python" />
  <img src="https://img.shields.io/badge/License-MIT-green" />
  <img src="https://img.shields.io/badge/Dataset-Kaggle%20Credit%20Card-orange" />
  <img src="https://img.shields.io/badge/Transactions-284%2C807-blueviolet" />
  <img src="https://img.shields.io/badge/Fraud%20Rate-0.173%25-red" />
</p>

> **Author:** Faheem Ahmad
> **Affiliation:** Clarkson University, Potsdam, New York, USA
> **Course:** Fraud Analytics

---

## Table of Contents

1. [Overview](#overview)
2. [Dataset](#dataset)
   - [Feature Description](#feature-description)
   - [Class Imbalance](#class-imbalance)
3. [Exploratory Data Analysis](#exploratory-data-analysis)
   - [Transaction Amount Distribution by Class](#1-transaction-amount-distribution-by-class)
   - [Log-Transformed Amount Distribution](#2-log-transformed-amount-distribution)
   - [Correlation Matrix Heatmap](#3-correlation-matrix-heatmap)
   - [Fraud Rate Over Time](#4-fraud-rate-over-time)
   - [Fraud Rate by Transaction Amount Bin](#5-fraud-rate-by-transaction-amount-bin)
   - [Pairplot of Top Correlated Features](#6-pairplot-of-top-correlated-features)
   - [Violin Plot of Amount by Class](#7-violin-plot-of-amount-by-class)
   - [Outlier Detection using IQR](#8-outlier-detection-using-iqr)
4. [Key Findings](#key-findings)
5. [Tools & Libraries](#tools--libraries)
6. [Project Structure](#project-structure)
7. [How to Run](#how-to-run)
8. [License](#license)

---

## Overview

This project performs a comprehensive **Exploratory Data Analysis (EDA)** on the [Kaggle Credit Card Fraud Detection dataset](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud). The goal is to uncover hidden patterns, temporal trends, and statistical anomalies that distinguish **fraudulent transactions** from legitimate ones — laying the groundwork for building effective fraud detection models.

The analysis covers:
- **Distribution analysis** of transaction amounts across fraud/non-fraud classes
- **Correlation analysis** to identify feature relationships and potential predictors
- **Temporal analysis** of fraud rate fluctuations over a 48-hour observation window
- **Binned fraud rate analysis** revealing which transaction amount ranges are most targeted by fraudsters
- **Multivariate feature exploration** via pairplots of top correlated features
- **Outlier detection** using the Interquartile Range (IQR) method

---

## Dataset

The dataset contains **284,807 credit card transactions** made by European cardholders over a period of **two days (48 hours)** in September 2013. It is one of the most widely used benchmarks for fraud detection research.

| Property | Value |
|---|---|
| **Total transactions** | 284,807 |
| **Fraudulent transactions** | 492 (0.173%) |
| **Legitimate transactions** | 284,315 (99.827%) |
| **Number of features** | 31 (Time, V1–V28, Amount, Class) |
| **Time span** | ~48 hours |
| **Source** | [Kaggle — Credit Card Fraud Detection](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud) |

### Feature Description

| Feature | Description |
|---|---|
| **Time** | Seconds elapsed since the first transaction in the dataset |
| **V1 – V28** | 28 anonymized features obtained via **PCA transformation** (original features are confidential) |
| **Amount** | Transaction amount in Euros |
| **Class** | Target variable — `0` = Legitimate, `1` = Fraud |

> **Note:** Features V1–V28 are the result of Principal Component Analysis (PCA) applied to the original features to protect cardholder privacy. This means the original feature names and meanings are not available.

### Class Imbalance

The dataset is **highly imbalanced** — only **0.173%** of transactions are fraudulent. This extreme skew is realistic for real-world fraud detection scenarios, where the vast majority of transactions are legitimate.

| Class | Count | Percentage |
|---|---|---|
| Legitimate (0) | 284,315 | 99.827% |
| Fraud (1) | 492 | 0.173% |

---

## Exploratory Data Analysis

### 1. Transaction Amount Distribution by Class

<p align="center">
  <img src="plots/boxplot_amount_by_class.png" width="70%" />
</p>
<p align="center"><i>Boxplot of transaction amount by class (0 = Legitimate, 1 = Fraud)</i></p>

**Observations:**
- **Non-fraud transactions (Class = 0):** The majority of transactions are small amounts (box compressed near 0), but there are many extreme outliers reaching as high as ~$25,000. The distribution is **highly right-skewed**.
- **Fraud transactions (Class = 1):** Transactions also tend to be small amounts, but outliers are not as extreme (most below ~$2,000). Fraudulent transactions show a **tighter spread** compared to non-fraud.
- **Key insight:** Fraudsters may attempt **lower-value transactions** to avoid triggering fraud detection systems. Both classes share similar median amounts, making amount alone insufficient for fraud detection.

---

### 2. Log-Transformed Amount Distribution

<p align="center">
  <img src="plots/histogram_log_amount_fraud_vs_nonfraud.png" width="70%" />
</p>
<p align="center"><i>Histogram of log(1 + Amount) comparing fraud vs. non-fraud density distributions</i></p>

**Observations:**
- **Non-fraud (orange):** Exhibits a large spike near 0 (many very small transactions), with density gradually decreasing as amounts increase.
- **Fraud (blue):** More **spread out across mid-range values** (log 2–6). Fraudulent transactions are relatively more common at medium-to-higher amounts.
- **Key insight:** The log transformation reveals that fraud tends to be relatively more common at **higher transaction amounts** — the blue distribution has heavier tails, suggesting fraudsters target mid-to-high value transactions.

---

### 3. Correlation Matrix Heatmap

<p align="center">
  <img src="plots/correlation_matrix_heatmap.png" width="85%" />
</p>
<p align="center"><i>Full 31×31 Pearson correlation matrix heatmap of all features</i></p>

**Observations:**

**Class (target) correlations:**
| Feature | Correlation with Class | Interpretation |
|---|---|---|
| V17 | -0.30 | Strongest — fraud associated with lower V17 values |
| V14 | +0.22 | Moderate positive |
| V10 | -0.22 | Moderate negative |
| V12 | -0.22 | Moderate negative |
| V4 | -0.11 | Weak negative |
| Amount | +0.005 | Nearly zero — amount alone is NOT a fraud predictor |

**Feature-to-feature correlations:**
- **Time vs V3:** -0.42 (moderate negative — later transactions tend to have lower V3 values)
- **Amount vs V7:** -0.39, **Amount vs V20:** +0.34 (strongest correlations with transaction amount)
- Most PCA features are **largely uncorrelated** with each other, as expected from PCA transformation

---

### 4. Fraud Rate Over Time

<p align="center">
  <img src="plots/fraud_rate_over_time_hourly.png" width="80%" />
</p>
<p align="center"><i>Hourly fraud rate over the 48-hour observation period</i></p>

**Observations:**
| Time Period | Fraud Rate | Pattern |
|---|---|---|
| **0–10 hours** | ~0.5–1.3% | Erratic, several spikes — bursts of early fraud attempts |
| **10–20 hours** | ~0.1–0.2% | Stable and low — fraud activity is rare |
| **27–29 hours** | >2.0% | **Sharp peak** — concentrated burst of fraudulent activity (highest in dataset) |
| **30–48 hours** | ~0.1–0.3% | Returns to low baseline with occasional small spikes |

**Key insight:** Fraud is **not uniformly distributed over time**. There are clear temporal patterns with concentrated bursts, particularly around hour 27–29. This suggests fraudsters may operate in coordinated time windows, possibly aligned with **off-peak hours** when monitoring may be reduced.

---

### 5. Fraud Rate by Transaction Amount Bin

<p align="center">
  <img src="plots/fraud_rate_by_amount_bin.png" width="70%" />
</p>
<p align="center"><i>Fraud rate (%) grouped by transaction amount ranges</i></p>

**Observations:**

| Amount Bin | Fraud Rate | Interpretation |
|---|---|---|
| **$0–10** | 0.25% | High — "test" transactions to validate stolen cards |
| **$10–50** | 0.06% | Lowest fraud rate |
| **$50–100** | 0.15% | Moderate |
| **$100–500** | 0.20% | Rising |
| **$500–1,000** | **0.42%** | **Highest** — sweet spot for fraudsters |
| **$1,000–5,000** | 0.31% | Still elevated |
| **$5,000+** | 0.00% | No fraud detected — too large, likely triggers manual review |

**Key insight:** Fraud follows a **bimodal pattern** across amount ranges:
1. **Small "test" transactions ($0–10)** — fraudsters validate stolen card details
2. **Mid-range transactions ($500–5,000)** — large enough for profit, small enough to avoid automated detection thresholds
3. **Very large transactions ($5,000+)** — avoided entirely, likely due to manual review triggers

---

### 6. Pairplot of Top Correlated Features

<p align="center">
  <img src="plots/pairplot_top_features.png" width="85%" />
</p>
<p align="center"><i>Pairplot of the top 5 features most correlated with fraud (V17, V14, V12, V10, V16)</i></p>

**Observations:**
- The **top 5 features** most correlated with the Class variable are: **V17, V14, V12, V10, V16**
- **KDE diagonal plots** show that fraud (orange) and non-fraud (blue) have **different density distributions** for each feature — particularly V17 and V14 where the separation is most visible
- **Scatter plots** reveal that fraud cases tend to cluster in specific regions of the feature space, though significant overlap exists due to the PCA transformation
- **V17** shows the clearest visual separation — fraud transactions are shifted toward more negative values
- The **overlap** between classes confirms that no single feature can perfectly separate fraud from legitimate transactions — a multi-feature approach is necessary

---

### 7. Violin Plot of Amount by Class

<p align="center">
  <img src="plots/violin_plot_log_amount_by_class.png" width="65%" />
</p>
<p align="center"><i>Violin plot of log(1 + Amount) showing distribution shape for each class</i></p>

**Observations:**
- **Non-fraud (Class 0):** Distribution covers a **wide range** (log amounts up to ~10, corresponding to raw amounts ~$22,000). Multiple dense bands appear at lower amounts (log 1–4), indicating many small transactions with some large ones.
- **Fraud (Class 1):** Distribution is **narrower** and concentrated in small-to-mid ranges (log 1–4, raw ~$0–50). A noticeable density extends to mid-values (log 5–7, raw ~$150–1,000), confirming that fraudsters also target **mid-sized transactions**.
- **Key insight:** The violin shape reveals that fraud transactions have a **more concentrated, less variable** amount distribution compared to legitimate transactions. The bimodal density in fraud suggests two strategies: small test amounts and mid-range exploitation.

---

### 8. Outlier Detection using IQR

<p align="center">
  <img src="plots/boxplot_iqr_outliers.png" width="80%" />
</p>
<p align="center"><i>Boxplot of transaction amount with IQR outliers highlighted in red</i></p>

**Method:**
```
Q1 = $5.60  |  Q3 = $77.17  |  IQR = $71.57
Lower bound = Q1 - 1.5 × IQR = -$101.75 (effectively $0)
Upper bound = Q3 + 1.5 × IQR = $184.49
```

**Results:**
| Metric | Value |
|---|---|
| **Total outliers detected** | 31,904 transactions |
| **Outlier percentage** | 11.2% of all transactions |
| **Outlier threshold** | > $184.49 |

**Key insight:** Over **31,000 transactions** exceed the IQR-based upper bound of ~$184. These are **not necessarily fraudulent** — they represent the natural long tail of legitimate high-value transactions. However, the IQR method provides a useful **first-pass filter** for identifying transactions that warrant closer examination. Combining IQR outlier flags with other features (V1–V28, Time) could improve fraud detection models.

---

## Key Findings

| # | Finding | Evidence |
|---|---|---|
| 1 | **Fraud is extremely rare** — only 0.173% of transactions | 492 out of 284,807 transactions |
| 2 | **Transaction amount alone cannot detect fraud** | Correlation with Class is only +0.005 |
| 3 | **V17 is the strongest fraud indicator** | Pearson correlation of -0.30 with Class |
| 4 | **Fraud has temporal patterns** | Sharp spike to >2% fraud rate at hours 27–29 |
| 5 | **Fraudsters prefer mid-range amounts ($500–1,000)** | Highest fraud rate bin at 0.42% |
| 6 | **Small "test" transactions ($0–10) are fraud-prone** | 0.25% fraud rate — card validation attempts |
| 7 | **Very large transactions ($5,000+) show zero fraud** | Likely triggers manual review, fraudsters avoid |
| 8 | **Multi-feature approach is essential** | No single feature provides clean class separation |
| 9 | **11.2% of transactions are statistical outliers** | 31,904 transactions exceed IQR upper bound ($184) |
| 10 | **Fraud transactions have less amount variability** | Narrower violin distribution vs. legitimate |

---

## Tools & Libraries

| Library | Purpose |
|---|---|
| **pandas** | Data loading, manipulation, groupby aggregations |
| **numpy** | Numerical operations, log transformation, inf/NaN handling |
| **matplotlib** | Core plotting engine for all visualizations |
| **seaborn** | Statistical visualizations (boxplot, violin, heatmap, pairplot, histplot) |

---

## Project Structure

```
FraudAnalytics-EDA/
│
├── FraudAnalytics_EDA.ipynb                          # Main Jupyter notebook (with outputs)
├── README.md                                          # This file
├── plots/
│   ├── boxplot_amount_by_class.png                    # Boxplot: Amount by Class
│   ├── histogram_log_amount_fraud_vs_nonfraud.png     # Histogram: log(1+Amount) by Class
│   ├── correlation_matrix_heatmap.png                 # Full correlation matrix heatmap
│   ├── fraud_rate_over_time_hourly.png                # Line chart: hourly fraud rate
│   ├── fraud_rate_by_amount_bin.png                   # Bar chart: fraud rate by amount bin
│   ├── pairplot_top_features.png                      # Pairplot: top 5 correlated features
│   ├── violin_plot_log_amount_by_class.png            # Violin: log(1+Amount) by Class
│   └── boxplot_iqr_outliers.png                       # Boxplot: IQR outliers highlighted
├── LICENSE                                            # MIT License
└── .gitignore                                         # Git ignore rules
```

---

## How to Run

### Prerequisites

```bash
pip install pandas numpy matplotlib seaborn
```

### Dataset Setup

1. Download the **Credit Card Fraud Detection** dataset from [Kaggle](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)
2. Place `creditcard.csv` in the project root directory
3. The CSV file is ~150 MB and contains 284,807 rows × 31 columns

### Running the Notebook

```bash
jupyter notebook FraudAnalytics_EDA.ipynb
```

> **Note:** The notebook loads the full dataset into memory. Ensure you have at least **1 GB of free RAM** available.

---

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

<p align="center">
  <i>Built at Clarkson University | Fraud Analytics Course</i>
</p>
