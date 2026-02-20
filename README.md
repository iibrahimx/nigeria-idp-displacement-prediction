# Nigeria IDP Displacement Prediction (Machine Learning)

A machine learning project that predicts key drivers of internal displacement in Nigeria using IOM Displacement Tracking Matrix (DTM) data from the Humanitarian Data Exchange (HDX).

This project builds an end-to-end pipeline covering:
data cleaning, merging multi-source assessments, exploratory analysis, feature engineering, handling class imbalance, model training, and evaluation.

---

## Project Summary

Internal displacement in Nigeria is driven largely by conflict-related factors, alongside communal clashes and natural disasters. Humanitarian response is often reactive, so this project explores whether displacement drivers can be predicted from demographic and contextual indicators to support earlier planning.

**Task:** Multi-class classification of displacement drivers:

- **Insurgency**
- **Communal Clash**
- **Natural Disaster**

**Models evaluated:**

- Logistic Regression
- Random Forest
- XGBoost (best overall in this evaluation)

**Key metrics used:**

- Macro F1-score (primary)
- Balanced accuracy
- Confusion matrix + classification report

---

## Data Source

Data is derived from the **International Organization for Migration (IOM) Displacement Tracking Matrix (DTM)** published via the **Humanitarian Data Exchange (HDX)**.

> Note: The raw datasets are **not included** in this repository.
> Please download them from HDX/IOM DTM and place them in the `data/` folder as described below.

---

## Repository Structure

```text
nigeria-idp-displacement-prediction/
│── notebooks/
│   └── Nigeria_Immigration.ipynb
│── data/        # ignored by git (place raw files here)
│── outputs/     # optional saved models
│── outputs/     # optional saved charts
│── requirements.txt
│── .gitignore
│── README.md
```

## Reproducibility

- Random seeds are fixed where applicable to support reproducible results.
- Results may vary slightly across environments due to library version differences.

## Selected Visualizations

Key plots generated during analysis are available in the `figures/` directory.

---

## Setup (Local)

### 1. Create and activate a virtual environment (recommended)

**Windows (PowerShell):**

```bash
python -m venv .venv
.venv\Scripts\activate
```

**macOS/Linux:**

```bash
python -m venv .venv
source .venv/bin/activate
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

## How to Run

### Option A: Run the notebook (recommended)

```bash
jupyter notebook
```

Open:
`notebooks/Nigeria_Immigration.ipynb`

### Option B: VS Code

- Install the Python + Jupyter extensions
- Open the notebook and run cells

## Data Placement

After downloading the required DTM files, place them here:

```bash
data/
  baseline.xlsx
  needs_monitoring.xlsx
```

Then ensure the notebook reads them using relative paths (example):

```bash
from pathlib import Path
DATA_DIR = Path("data")

df = pd.read_excel(DATA_DIR / "baseline.xlsx")
df2 = pd.read_excel(DATA_DIR / "needs_monitoring.xlsx")
```

## Method Overview

### 1. Data Cleaning

- Remove metadata/header rows
- Standardize categorical values and fix typos
- Handle missing values (median for numeric where appropriate, placeholders for categorical)

### 2. Merge Datasets

- Merge on standardized State and LGA keys

### 3. Exploratory Data Analysis (EDA)

- Distribution of displacement reasons
- Most affected states
- Time-based trends (monthly peaks)
- Priority needs and barriers

### 4. Feature Engineering

- `avg_hh_size` (individuals / households)
- `male_share` (male / (male + female))

### 5. Modeling

- Train/test split with stratification
- One-hot encoding for categorical features
- Standard scaling for numeric features
- Class-weighting to address severe imbalance

### 6. Evaluation

- Macro F1-score, balanced accuracy, confusion matrix, classification report

## Results (High-level)

In this project run, XGBoost produced the strongest overall performance on the imbalanced 3-class task, achieving high macro-F1 and balanced accuracy while maintaining clean separation in the confusion matrix.

(See the notebook for full metrics, plots, and evaluation outputs.)

## Notes & Limitations

- This work focuses on predicting displacement drivers from available assessment indicators; results depend on data quality and coverage.
- The dataset is highly imbalanced (insurgency dominates), so careful evaluation using macro-F1 and balanced accuracy is necessary.
- This repository is intended for learning/research and is not an operational early-warning system.

## Author

Ibrahim Ibrahim
