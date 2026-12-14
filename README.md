# Bank Marketing Subscription Prediction

A machine learning project for **CSE352 -- Machine Learning and Pattern
Recognition**. The project uses the Bank Marketing dataset from the UCI
Machine Learning Repository to predict whether a client will subscribe
to a bank term deposit.

## Project objective

This is a **supervised binary classification** task.

-   **Input:** Client information and previous marketing campaign
    information.
-   **Target:** `y`, indicating whether the client subscribed to a term
    deposit.
-   `no` is encoded as `0`.
-   `yes` is encoded as `1`.

The project question is:

> Can we predict whether a client will subscribe to a bank term deposit
> using information about the client and previous marketing campaigns?

## Dataset

-   **Dataset:** Bank Marketing
-   **Repository:** UCI Machine Learning Repository
-   **Dataset ID:** 222
-   **Source:** https://archive.ics.uci.edu/dataset/222/bank+marketing
-   **Selected file:** `bank-additional-full.csv`
-   **Original dataset size:** 41,188 observations and 20 input
    features, plus the target column.
-   **Observation:** Each row represents a client contacted during a
    Portuguese bank's telephone marketing campaign.

The notebook downloads the official UCI archive and extracts
`bank-additional-full.csv` if the CSV is not already present in the
working directory.

## Project workflow

The notebook follows the project milestones through Week 13.

### Week 10 -- Dataset selection

-   Select the UCI Bank Marketing dataset.
-   Define the binary classification objective.
-   Describe what each row represents and explain the main features.

### Week 11 -- Data exploration and preprocessing

-   Inspect dataset dimensions, data types, descriptive statistics, and
    class distribution.
-   Check duplicate rows and missing values.
-   Explore numerical and categorical features and numerical
    correlations.
-   Remove duplicate observations.
-   Exclude `duration` because it is only known after the call and would
    cause target leakage for a prediction made before contacting the
    client.
-   Replace the special `pdays = 999` value with a
    `previously_contacted` indicator.
-   Split the data into training and held-out test sets using an 80/20
    stratified split.
-   Remove selected redundant economic features.
-   Impute missing values, scale numerical features, and one-hot encode
    categorical features.

### Week 12 -- Model implementation and comparison

Three classifiers are compared:

1.  **Logistic Regression**
2.  **Decision Tree**
3.  **Linear Support Vector Machine (LinearSVC)**

The models are evaluated using **5-fold Stratified Cross-Validation** on
the training set. The same folds are used for each model.

The notebook reports precision, recall, and F1-score for the positive
class (`yes`), along with the mean and standard deviation across folds.
The model with the highest mean cross-validation F1-score is selected as
the final candidate. Precision, recall, and consistency are also
considered when interpreting the result.

Preprocessing is included inside each model pipeline so that imputation,
scaling, and encoding are fitted separately within each cross-validation
training fold.

### Week 13 -- Final evaluation and PCA

-   Fit a fresh copy of the selected pipeline on the complete training
    set.
-   Evaluate it on the held-out test set.
-   Report accuracy, precision, recall, and F1-score.
-   Display a confusion matrix and classification report.
-   Apply Principal Component Analysis (PCA), fitting preprocessing and
    PCA on training features only.
-   Project the test observations onto two principal components.
-   Plot the same test observations once using their true labels and
    once using the model's predicted labels.
-   Report the explained variance of PC1, PC2, and their combined total.
-   Discuss findings and limitations.

**The held-out test set is kept separate from model selection and model
fitting.** It is used for the final evaluation and the required test-set
visualizations.

## Repository contents

``` text
.
├── Machine_Learning_Project_Week13.ipynb
└── README.md
```

The notebook contains the project explanation, Python code,
visualizations, evaluation, and interpretation for Weeks 10--13.

## Requirements

The notebook uses Python 3 and the following main libraries:

-   NumPy
-   pandas
-   Matplotlib
-   Seaborn
-   scikit-learn
-   SciPy
-   Jupyter Notebook

## Setup and execution

### 1. Clone the repository

``` bash
git clone <YOUR_REPOSITORY_URL>
cd <YOUR_REPOSITORY_FOLDER>
```

Replace the placeholders with your GitHub repository URL and folder
name.

### 2. Create and activate a virtual environment (recommended)

**Windows PowerShell:**

``` powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**macOS / Linux:**

``` bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

``` bash
python -m pip install numpy pandas matplotlib seaborn scikit-learn scipy jupyter
```

### 4. Start Jupyter Notebook

``` bash
jupyter notebook
```

Open `Machine_Learning_Project_Week13.ipynb` and run the cells from top
to bottom.

The notebook attempts to download the dataset from the official UCI
archive if `bank-additional-full.csv` is not already in the notebook's
working directory. An internet connection is therefore needed for the
first download unless the dataset file is supplied locally.

## Reproducibility

The notebook uses a fixed random seed (`RANDOM_STATE = 42`) for the
train/test split and relevant randomized procedures. The
cross-validation strategy uses five stratified folds with shuffling.

Run the notebook from the first cell in order. The model comparison
table, selected classifier, final test metrics, confusion matrix, PCA
explained variance, and PCA plots are generated by executing the
notebook.

**Note:** Numerical results are generated at runtime and are
intentionally not hard-coded in this README. They may depend on the
execution environment and the exact library versions.

## Team

Add the team members' names and student IDs here.

## References

-   UCI Machine Learning Repository, **Bank Marketing**:
    https://archive.ics.uci.edu/dataset/222/bank+marketing
-   Scikit-learn documentation: https://scikit-learn.org/stable/
