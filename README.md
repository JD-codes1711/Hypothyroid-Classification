# Hypothyroid Disease Classification

A notebook-based machine learning project exploring thyroid disease data and classifying the `binaryClass` target. It covers data inspection, exploratory analysis, preprocessing, model comparison, tuning, and interpretation. Results are those recorded in the notebook and should be reviewed before reuse.

## Project files

- `hypothyroid_classification.ipynb` - analysis and model development notebook, including its saved outputs.
- `hypothyroid_classification.csv` - dataset used by the notebook (3,772 rows and 30 columns).
- `assignment_brief.docx` - the course assignment brief supplied with the project.

The assignment brief is included as reference material. Its contents describe the coursework requirements; this README documents the files and setup for this repository.

## Notebook workflow

The notebook is organized into phases for:

1. Inspecting the dataset and missing values.
2. Exploring feature distributions, class balance, and outliers.
3. Preparing features through imputation, encoding, duplicate handling, and scaling.
4. Splitting the data and comparing classification models.
5. Tuning models and reviewing feature importance and evaluation plots.

Models in the notebook include logistic regression, decision tree, random forest, k-nearest neighbors, support vector classification, Gaussian Naive Bayes, AdaBoost, and bagging.

## Setup

From this directory, create and activate a Python virtual environment, then install the notebook dependencies:

```bash
python -m venv .venv
```

On Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

On macOS or Linux:

```bash
source .venv/bin/activate
```

Install the packages used by the notebook and launch Jupyter:

```bash
python -m pip install numpy pandas scipy scikit-learn imbalanced-learn matplotlib seaborn jupyter
jupyter notebook hypothyroid_classification.ipynb
```

## Dataset attribution

The supplied assignment brief identifies the UCI Machine Learning Repository's Thyroid Disease collection as the dataset source. The UCI entry contains multiple thyroid datasets; cite the source when reusing this data:

- Quinlan, R. (1986). [Thyroid Disease](https://archive.ics.uci.edu/dataset/102/thyroid+disease). UCI Machine Learning Repository. DOI: [10.24432/C5D010](https://doi.org/10.24432/C5D010).
- The UCI entry lists the dataset under a [CC BY 4.0 license](https://creativecommons.org/licenses/by/4.0/). This attribution applies to the dataset as described by UCI; check the provenance of derived copies when redistributing them.

This is an educational machine learning exercise, not a clinical diagnostic tool.