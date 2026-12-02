# Machine Learning Capstone Project
## Cardiovascular Disease Dataset

This project applies three machine-learning task types to the Cardiovascular Disease dataset:

- **Regression:** Linear Regression to predict patient weight.
- **Classification:** Logistic Regression to predict cardiovascular disease (`cardio`: 0/1).
- **Clustering:** K-Means to explore patient groups without using the `cardio` label.

## Repository Structure

```text
ML-Capstone-Project/
├── data/
│   └── cardio_train.csv
├── notebooks/
│   └── ML_Capstone_Cardiovascular_Code_Only.ipynb
├── results/
│   ├── cardiovascular_disease_cleaned.csv
│   └── cardiovascular_disease_clustered.csv
├── README.md
└── project_report.pdf
```

## Dataset

- **Name:** Cardiovascular Disease Dataset
- **Publisher:** Kaggle user Sulianova
- **Source:** https://www.kaggle.com/datasets/sulianova/cardiovascular-disease-dataset
- **Original size:** 70,000 records
- **Format:** CSV (semicolon-separated in the commonly distributed `cardio_train.csv` file)

The notebook expects these columns: `id, age, gender, height, weight, ap_hi, ap_lo, cholesterol, gluc, smoke, alco, active, cardio`.

## Environment Setup

Python 3.9+ is recommended.

```bash
python -m venv .venv
```

Activate it:

**Windows**
```bash
.venv\\Scripts\\activate
```

**macOS / Linux**
```bash
source .venv/bin/activate
```

Install dependencies:

```bash
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
```

## Running the Notebook

1. Clone or download this repository.
2. Open the notebook in Google Colab or Jupyter.
3. Download `cardio_train.csv` from the Kaggle dataset page above.
4. Run the notebook cells from top to bottom. In Google Colab, the notebook opens a file-upload dialog; upload the CSV when prompted.
5. The notebook saves the cleaned and clustered datasets after execution.

## Results Summary

| Task | Model | Results |
|---|---|---|
| Regression | Linear Regression | MSE = 163.6232, RMSE = 12.7915, R² = 0.2012 |
| Classification | Logistic Regression | Accuracy = 72.75%, Precision = 75.62%, Recall = 66.28%, F1 = 70.64% |
| Clustering | K-Means | Selected K = 2, Silhouette Score = 0.2271 |

### Classification Confusion Matrix

| | Predicted 0 | Predicted 1 |
|---|---:|---:|
| Actual 0 | 5,483 | 1,451 |
| Actual 1 | 2,289 | 4,500 |

There are 2,289 false negatives. In a health-related screening context, missed positive cases are an important limitation. This educational model is not intended for clinical diagnosis.

### Clustering Interpretation

The two clusters contain 44,479 and 24,136 records. The second cluster has higher average weight, blood pressure, and cholesterol in the notebook's cluster summary. The silhouette score indicates relatively weak separation between clusters.

## Project Report

See [`project_report.pdf`](project_report.pdf) for the introduction, preprocessing and EDA, modeling results, conclusion, and limitations.

## Google Colab Notebook

**Add the current shareable Colab link here before submission.** Set access to **Anyone with the link – Viewer**, or grant access to the grading team.

## Notes

- The cleaning rules removed 1,385 records from the original 70,000, leaving 68,615.
- The cleaned dataset had no missing values and no duplicate rows according to the notebook's checks.
- The notebook found 1,749 BMI values above 40 and 6 below 14. These were inspected but not removed by the current cleaning rules.
- Replace/add the actual Colab URL and public GitHub repository URL before final submission.
