# Water Quality Prediction and Analysis

## Project Overview

**Water Quality Prediction and Analysis** is a machine learning project
that predicts whether a water sample is potable (suitable for drinking)
or non-potable based on measured water quality parameters.

The project uses a labelled water potability dataset and compares
multiple classification algorithms. It demonstrates a machine learning
workflow involving data exploration, preprocessing, visualization, model
training, evaluation, and prediction.

> **Important:** This is an educational and preliminary decision-support
> project. A model prediction is not a certification that water is safe
> to drink. Drinking-water safety must be established through
> appropriate laboratory testing and applicable standards.

## Problem Statement

Water may contain physical and chemical impurities that make it
unsuitable for consumption, even when those impurities cannot be
identified by appearance alone. Laboratory testing is important but may
not always be immediately accessible. This project explores how machine
learning can analyse water quality measurements and provide an initial
prediction of whether a sample is potable or non-potable.

## Objectives

-   Explore and understand a water quality dataset.
-   Identify missing values, duplicate records, and target-class
    distribution.
-   Visualize water quality features and their relationships.
-   Prepare the data for machine learning while avoiding data leakage.
-   Train and compare classification models.
-   Evaluate predictions using classification metrics.
-   Save trained models for later use.
-   Demonstrate prediction on a sample of water quality measurements.

## Dataset

The dataset contains **3,276 records** and **10 columns**: nine input
features and one target column.

  Column              Description
  ------------------- ------------------------------------------------
  `ph`                pH value of the water
  `Hardness`          Water hardness
  `Solids`            Total dissolved solids
  `Chloramines`       Chloramines concentration
  `Sulfate`           Sulfate concentration
  `Conductivity`      Electrical conductivity
  `Organic_carbon`    Organic carbon concentration
  `Trihalomethanes`   Trihalomethanes concentration
  `Turbidity`         Water turbidity
  `Potability`        Target label: `0` = non-potable, `1` = potable

The supplied dataset has missing values in `ph` (491), `Sulfate` (781),
and `Trihalomethanes` (162), and no duplicate records were found in the
initial inspection. The target counts are 1,998 non-potable samples and
1,278 potable samples.

**Dataset file:** `dataset/water_potability.csv`

## Technologies Used

-   **Python** -- Programming language
-   **Jupyter Notebook** -- Development environment
-   **Pandas** -- Data loading and manipulation
-   **NumPy** -- Numerical operations
-   **Matplotlib** and **Seaborn** -- Data visualization
-   **Scikit-learn** -- Preprocessing, model training, and evaluation
-   **Joblib** -- Saving and loading trained models
-   **Git** and **GitHub** -- Version control and project hosting

## Machine Learning Models

The notebook trains and compares:

1.  Logistic Regression
2.  Decision Tree Classifier
3.  Random Forest Classifier

Identify the best-performing model from the actual evaluation results
after running the notebook. Do not assume a model is best without
checking the metrics.

## Project Workflow

1.  **Load the dataset** -- Read the CSV file into a Pandas DataFrame.
2.  **Explore the data** -- Inspect rows, columns, data types, summary
    statistics, missing values, duplicates, and target distribution.
3.  **Visualize the data** -- Plot feature distributions, boxplots,
    correlations, and feature comparisons by potability.
4.  **Prepare the data** -- Separate features and target, then create a
    stratified training and testing split.
5.  **Preprocess the data** -- Use median imputation for missing
    numerical values. Apply feature scaling in the Logistic Regression
    pipeline; tree-based models do not require the same scaling.
6.  **Train models** -- Fit the three classification algorithms using
    preprocessing pipelines.
7.  **Evaluate models** -- Compare accuracy, precision, recall, and
    F1-score; inspect confusion matrices.
8.  **Analyse features** -- Review feature importance for the tree-based
    models.
9.  **Make a sample prediction** -- Use a held-out test sample to
    demonstrate model prediction.
10. **Save models** -- Export trained pipelines with Joblib for later
    loading.

## Repository Structure

``` text
WaterQualityPrediction/
├── dataset/
│   └── water_potability.csv
├── notebooks/
│   └── Water_Quality_Prediction.ipynb
├── models/
│   └── (trained .pkl files are kept locally and excluded from GitHub)
├── outputs/
│   └── (generated evaluation files, if saved)
├── README.md
└── .gitignore
```

Your actual folder may contain additional files generated while running
the notebook.

## How to Run the Project

### 1. Clone the repository

``` bash
git clone https://github.com/<your-github-username>/<your-repository-name>.git
cd <your-repository-name>
```

### 2. Install the required libraries

``` bash
python -m pip install pandas numpy matplotlib seaborn scikit-learn jupyter joblib
```

### 3. Open Jupyter Notebook

``` bash
jupyter notebook
```

Open `notebooks/Water_Quality_Prediction.ipynb` and run the notebook
cells from top to bottom.

If the notebook uses paths relative to the project root, start Jupyter
from the project root folder. Confirm that the dataset path points to
`dataset/water_potability.csv`.

## Evaluation

The models are evaluated using:

-   **Accuracy:** Overall proportion of correct predictions.
-   **Precision:** Of the samples predicted as potable, the proportion
    that are actually potable.
-   **Recall:** Of the actually potable samples, the proportion
    correctly identified.
-   **F1-score:** Harmonic mean of precision and recall.
-   **Confusion matrix:** Shows correct and incorrect predictions for
    each class.

Because the target classes are not equally represented, accuracy alone
may not provide a complete picture. Precision, recall, F1-score, and the
confusion matrix should also be considered. In a real drinking-water
safety setting, the consequences of false-safe predictions must be
carefully assessed.

Add the actual metric values and identify the best model only after
running the notebook. Do not enter estimated or fabricated scores.

## Limitations

-   The model is limited by the quality, size, and coverage of the
    available dataset.
-   Missing-value imputation can affect model behaviour.
-   Water quality can vary by location, season, source, and treatment
    process.
-   The dataset may not include every contaminant or parameter required
    by drinking-water standards.
-   Performance on this dataset does not guarantee performance on new
    real-world samples.
-   A prediction cannot replace certified laboratory analysis or
    regulatory assessment.

## Future Scope

-   Connect IoT water-quality sensors for continuous measurement.
-   Build a web application for entering water-quality values and
    viewing predictions.
-   Develop a mobile application for easier access.
-   Test additional algorithms and perform hyperparameter tuning.
-   Validate the model using larger datasets from different regions and
    water sources.
-   Deploy the model through Flask or FastAPI.
-   Add explainable AI methods to interpret the influence of
    water-quality features.

## End Users

Potential users include water-quality laboratories, municipal
water-supply departments, environmental monitoring agencies,
researchers, students, and water-treatment facilities. The system is
intended to support preliminary analysis, not replace professional
testing.

## Author / Project Information

-   **Project Title:** Water Potability Test -- Water Quality Prediction
    and Analysis
-   **Team Name:** MASKED HUNTERS
-   **College Name:** Add your college name
-   **AICTE Student ID:** Add the ID from your offer letter
-   **GitHub Repository:** Add your repository URL

## Disclaimer

This project is developed for academic and learning purposes. It does
not provide official drinking-water certification or
medical/public-health advice. Always use approved laboratory testing and
relevant drinking-water standards to determine whether water is safe for
consumption.
