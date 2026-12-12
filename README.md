# Heart Disease Prediction Project

> Team project (Team 7), forked from [ahmedalii3/Heart_Disease_Prediction](https://github.com/ahmedalii3/Heart_Disease_Prediction).

## Overview

This project aims to predict the presence of heart disease using the UCI Heart Disease dataset (920 patients from Cleveland, Hungary, Switzerland and VA Long Beach). By leveraging various machine learning algorithms, we developed models to assist healthcare professionals in making informed diagnostic decisions. The project evaluates the performance of multiple algorithms and explores potential enhancements for future work.

## EDA

Exploratory Data Analysis (EDA)
In this project, we performed an Exploratory Data Analysis (EDA) to understand the structure and distribution of the dataset. The key steps in the EDA included:

Descriptive Statistics: We used methods such as .describe() and .info() to summarize the dataset's characteristics, including data types, missing values, and statistical measures (mean, median, mode, etc.).

Visualization: Several visualizations were created to explore data distributions and relationships between features:
- Histograms for numerical features like age.
- Pie charts and count plots for categorical features like sex and dataset location.
- Correlation matrix to identify potential relationships between numerical variables.
  
Missing Data Handling: We identified and accounted for missing values in features like trestbps, chol, slope, and ca.

The EDA was applied to all features in the dataset, ensuring a comprehensive understanding of the data before proceeding to the preprocessing stage.

## Preprocessing

Dealing with Outliers, Missing Values, and Duplicates
1. Outliers
We identified outliers in the numeric columns (age, trestbps, chol, thalch, oldpeak) using boxplots. Outliers were retained as they provided valuable information, except for a single erroneous row with trestbps equal to 0, which was removed.

2. Handling Missing Values
We applied an imputation strategy based on column types:

Categorical Columns: Used a Random Forest classifier to impute missing values.
Numeric Columns: Used a Random Forest regressor to impute missing values.
Accuracy scores and error metrics were calculated for imputed values, ensuring the process's reliability.

3. Renaming Columns
Column names were standardized for consistency:
Spaces were removed.
Boolean values were encoded.
Target variable was simplified to binary (0: No disease, 1: Disease).

4. Feature Engineering
New dataset was generated with essential features.
Some variables (e.g., num) were recoded, and binary encodings were applied to features like sex, fbs, and exang.

Where the final correlation matrix between features is as follow.
![image](https://github.com/user-attachments/assets/584255f1-cbef-4cbf-93a3-0472a761c8a6)


## Key Findings

- **XGBoost**: Achieved the highest test accuracy of 86.96%, demonstrating strong predictive power and generalizability.
- **Random Forest**: Test accuracy of 83.70%, indicating robust performance but slight overfitting.
- **SVM**: Test accuracy of 82.97%, effectively finding optimal hyperplanes for classification.
- **KNN**: Test accuracy of 84.42%, capturing local patterns effectively.
- **Naive Bayes**: Test accuracy of 83.33%, providing a good balance between bias and variance.
- **Logistic Regression**: Test accuracy of 84.42%, offering straightforward and efficient predictions.

## Future Work

Potential enhancements for the predictive models include:
- **Ensemble Learning**: Implementing advanced methods like stacking to combine multiple models for improved performance.
- **Deep Learning**: Exploring CNNs and RNNs to capture complex patterns and temporal relationships.
- **Feature Engineering**: Developing sophisticated techniques to capture non-linear relationships.
- **Model Interpretability**: Utilizing SHAP values to align model predictions with medical expertise.
- **Class Imbalance Handling**: Applying methods such as SMOTE or cost-sensitive learning to improve performance on minority classes.
- **Integration of Additional Data**: Incorporating genetic, lifestyle, and longitudinal health data for more comprehensive models.

## Installation

1. Clone the repository:
    ```sh
    git clone https://github.com/AliBadran716/heart_disease_prediction.git
    cd heart_disease_prediction
    ```

2. Create a virtual environment and activate it:
    ```sh
    python -m venv env
    source env/bin/activate   # On Windows, use `env\Scripts\activate`
    ```

3. Install the required packages:
    ```sh
    pip install -r requirements.txt
    ```

## Usage

1. Start Jupyter and open `Team_7_Machine_Learning_Project.ipynb`:
    ```sh
    jupyter notebook
    ```
2. Run the cells in order. The notebook downloads the dataset itself from [Public-Datasets](https://github.com/AliBadran716/Public-Datasets/tree/main/UCI%20Heart%20Disease%20Data), so you need an internet connection but no local data file.

## Results

Model performance metrics and visualizations for each algorithm are in the notebook, and the test accuracies are summarized under Key Findings above.

## Contributing

Contributions are welcome! Please open an issue or submit a pull request for any improvements or new features.

