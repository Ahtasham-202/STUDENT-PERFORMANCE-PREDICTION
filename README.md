# Student Dropout Prediction Using Machine Learning

The project compares three classification models:

-   Logistic Regression
-   Decision Tree
-   Random Forest

The target variable is `Target`, with three classes: `Dropout`,
`Enrolled` and `Graduate`.

## Dataset

The project uses the **Predict Students' Dropout and Academic Success**
dataset from the UCI Machine Learning Repository.

Dataset page:
https://archive.ics.uci.edu/dataset/697/predict+students+dropout+and+academic+success

The dataset contains 4,424 student records. The notebook reads the
dataset using a semicolon (`;`) separator.

Place the dataset file at:

``` text
datasets/data.csv
```

The notebook also checks for `data.csv` in the project root if the
`datasets` folder is not present.

## Requirements

The notebook uses the following Python libraries:

-   pandas
-   numpy
-   matplotlib
-   seaborn
-   scikit-learn
-   joblib

The first notebook code cell checks whether these libraries are
available. If any are missing, it attempts to install them using `pip`.

You can also install the packages manually from a terminal:

``` bash
python -m pip install pandas numpy matplotlib seaborn scikit-learn joblib
```

## How to run

1.  Download or clone the project repository.
2.  Ensure that `AHTASHAM DISSERTATION.ipynb` and the
    `datasets/data.csv` file are in the expected locations.
3.  Open the notebook in Jupyter Notebook, JupyterLab or Visual Studio
    Code with the Jupyter extension.
4.  Select a Python environment with permission to install the required
    libraries if needed.
5.  Run the notebook from the first cell in order.

The notebook contains markdown headings for the analysis sections. Its
code cells display the data checks, visualisations, model evaluation
tables and matrices as outputs.

## Experimental design

The notebook follows the research design specified for this project:

-   A stratified 80:20 training and test split.
-   Random seed: `42`.
-   Five-fold stratified cross-validation on the training data.
-   Grid search for model hyperparameters using macro-F1.
-   Final model evaluation on the held-out test set.
-   Evaluation measures include accuracy, precision, recall, F1-score,
    balanced accuracy and confusion matrices.
-   Dropout-class performance is examined separately, with particular
    attention to recall and F1-score.
-   Permutation feature importance is calculated using ten repeats.
-   Group-level dropout recall checks are included where the available
    group sizes permit.

Preprocessing is fitted within model pipelines. Post-enrolment academic
variables are excluded from the eligible predictors to reduce the risk
of data leakage.

## Outputs

The notebook saves analysis results in the `outputs/` directory. These
include:

-   Data quality summaries.
-   Target distribution and predictor distribution figures.
-   Cross-validation comparison.
-   Test-set metrics and class-level metrics.
-   Confusion matrices.
-   Dropout performance comparison.
-   Permutation feature importance.
-   Group performance checks.
-   Fitted model pipelines.
-   `model_summary.json`, which records key experimental settings and
    the selected model.

