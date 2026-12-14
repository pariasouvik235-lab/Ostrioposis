# Osteoporosis Prediction Using Machine Learning

## Project Overview

This project uses machine learning classification algorithms to predict
the osteoporosis status recorded in a patient dataset. It is implemented
in a Jupyter Notebook and demonstrates a basic end-to-end workflow:
loading data, checking and cleaning missing values, encoding categorical
features, training classifiers, evaluating predictions, and saving a
trained model.

> **Disclaimer:** This is an educational machine learning project, not a
> medical diagnostic tool. Its predictions must not be used to make
> healthcare decisions.

## Project Workflow

1.  Load the dataset from `osteoporosisfinal.csv` using Pandas.
2.  Inspect the dataset, columns, dimensions, unique values, and missing
    values.
3.  Remove the `Id`, `Race`, and `Medications` columns.
4.  Remove rows containing missing values.
5.  Convert categorical columns to numeric values using Scikit-learn's
    `LabelEncoder`.
6.  Separate the input features (`X`) from the target (`y`). The
    notebook uses the final remaining column as the target.
7.  Split the data into training and test sets using an 80:20 split and
    `random_state=42`.
8.  Train and evaluate six classification models.
9.  Generate confusion matrices and classification reports.
10. Save the trained K-Nearest Neighbors model as `model.pkl` using
    Pickle.

## Algorithms Implemented

-   K-Nearest Neighbors (KNN), with `n_neighbors=5`
-   Support Vector Machine (SVM), with a linear kernel
-   Logistic Regression
-   Gaussian Naive Bayes
-   Decision Tree Classifier
-   Random Forest Classifier, with `n_estimators=10`

The notebook evaluates each model using a confusion matrix and
Scikit-learn's classification report, which includes precision, recall,
F1-score, and support. No fixed accuracy result is stated here because
model metrics depend on the dataset and execution environment.

## Technologies and Libraries

-   Python
-   Jupyter Notebook
-   NumPy
-   Pandas
-   Matplotlib
-   Seaborn
-   Scikit-learn
-   MLxtend
-   Pickle (Python standard library)

## Repository Structure

``` text
Osteoporosis-Prediction/
├── oestroprocis.ipynb
├── osteoporosisfinal.csv
├── model.pkl              # Generated when the notebook is run
└── README.md
```

Keep the dataset file in the same directory as the notebook, or update
the CSV path in the notebook if it is stored elsewhere.

## Getting Started

### 1. Clone the repository

``` bash
git clone <YOUR-GITHUB-REPOSITORY-URL>
cd Osteoporosis-Prediction
```

Replace `<YOUR-GITHUB-REPOSITORY-URL>` with the URL of your GitHub
repository.

### 2. Create and activate a virtual environment (recommended)

**Windows PowerShell:**

``` powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

**macOS / Linux:**

``` bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

``` bash
pip install numpy pandas matplotlib seaborn scikit-learn mlxtend notebook
```

### 4. Start Jupyter Notebook

``` bash
jupyter notebook
```

Open `oestroprocis.ipynb` in the browser and run the cells in order.

## Loading the Saved Model

After running the notebook, the trained KNN model is saved as
`model.pkl`. You can load it with:

``` python
import pickle

with open("model.pkl", "rb") as file:
    knn_model = pickle.load(file)
```

The model expects input features in the same order and with the same
preprocessing/encoding used during training. The notebook currently
saves the classifier only; it does not save the fitted encoders or a
complete preprocessing pipeline.

**Security note:** Only load Pickle files from sources you trust.
Loading an untrusted Pickle file can execute arbitrary code.

## Notes and Limitations

-   The CSV dataset is required to run the notebook and is not created
    by the notebook.
-   Missing-value handling currently removes rows with missing values.
-   The notebook uses `LabelEncoder` separately on categorical feature
    columns. For future deployment, preserve and reuse the fitted
    encoders rather than fitting new encoders on incoming data.
-   The notebook does not include feature scaling, hyperparameter
    tuning, cross-validation, or a deployed web interface.
-   Results can vary with the dataset and installed library versions.

## Future Enhancements

-   Build a reusable preprocessing and prediction pipeline.
-   Evaluate models with cross-validation and additional metrics.
-   Tune model hyperparameters and assess class imbalance.
-   Add a user interface with Streamlit or Flask.
-   Document the dataset source, feature definitions, and intended use.


Machine Learning Project | Python | Healthcare Data Analysis
