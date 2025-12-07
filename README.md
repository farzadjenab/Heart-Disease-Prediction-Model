# Heart Disease Prediction Model

## Table of Contents
- [Project Overview](#project-overview)
- [Dataset](#dataset)
- [Features](#features)
- [Methodology](#methodology)
  - [Data Loading and Initial Inspection](#data-loading-and-initial-inspection)
  - [Exploratory Data Analysis (EDA)](#exploratory-data-analysis-eda)
  - [Data Preprocessing](#data-preprocessing)
  - [Model Training and Evaluation](#model-training-and-evaluation)
- [Results](#results)
- [Installation](#installation)
- [Usage](#usage)
- [Contributing](#contributing)
- [License](#license)
- [Contact](#contact)

## Project Overview
This project focuses on building a predictive model for heart disease using a comprehensive dataset of patient health information. The goal is to identify individuals at risk of heart disease based on various clinical parameters. The process involves thorough exploratory data analysis, data preprocessing to handle categorical features and missing values, and training a Logistic Regression model. The model's performance is then evaluated using standard metrics such as accuracy, confusion matrix, and cross-validation.

## Dataset
The dataset used in this project is `heart.csv`, which contains various health metrics and a target variable indicating the presence or absence of heart disease. It comprises 918 entries and 12 features.

## Features
The dataset includes the following features:

*   **Age**: Age of the patient (numeric)
*   **Sex**: Sex of the patient (M: Male, F: Female)
*   **ChestPainType**: Type of chest pain experienced (ATA: Asymptomatic, NAP: Non-Anginal Pain, ASY: Atypical Angina, TA: Typical Angina)
*   **RestingBP**: Resting blood pressure (mm Hg) (numeric)
*   **Cholesterol**: Serum cholesterol (mm/dl) (numeric)
*   **FastingBS**: Fasting blood sugar (1: if FastingBS > 120 mg/dl, 0: otherwise)
*   **RestingECG**: Resting electrocardiogram results (Normal, ST: having ST-T wave abnormality, LVH: showing probable or definite left ventricular hypertrophy by Estes' criteria)
*   **MaxHR**: Maximum heart rate achieved (numeric)
*   **ExerciseAngina**: Exercise-induced angina (Y: Yes, N: No)
*   **Oldpeak**: Previous peak (numeric, ST depression induced by exercise relative to rest)
*   **ST_Slope**: The slope of the peak exercise ST segment (Up: upsloping, Flat: flat, Down: downsloping)
*   **HeartDisease**: Target variable (1: presence of heart disease, 0: absence of heart disease)

## Methodology

### Data Loading and Initial Inspection
The project begins by loading the `heart.csv` dataset into a Pandas DataFrame. Initial steps involve checking the data types, identifying missing values, and obtaining descriptive statistics for numerical columns.

### Exploratory Data Analysis (EDA)
EDA is performed to understand the distribution of features and their relationships. Key visualizations include:
-   Histograms for numerical features to observe their distributions.
-   A correlation matrix heatmap to understand the linear relationships between numerical variables.
-   Analysis of the target variable (`HeartDisease`) distribution.
-   Scatter plots (e.g., Age vs. MaxHR) and box plots (e.g., Age distribution based on Heart Disease) to visualize relationships between specific features and the target.

### Data Preprocessing
Before model training, the data undergoes several preprocessing steps:
-   **Categorical Feature Encoding**: Categorical columns such as `Sex`, `ChestPainType`, `RestingECG`, `ExerciseAngina`, and `ST_Slope` are converted into numerical representations using `LabelEncoder`.
-   **Missing Value Handling**: Any remaining missing values are filled using the mode of their respective columns.
-   **Data Splitting**: The dataset is split into features (X) and the target variable (y). Then, it's further divided into training and testing sets (80% training, 20% testing) to ensure robust model evaluation.

### Model Training and Evaluation
-   **Model Selection**: A Logistic Regression model is chosen for its interpretability and effectiveness in binary classification tasks.
-   **Training**: The model is trained on the preprocessed training data.
-   **Evaluation**: The model's performance is assessed using:
-   **Accuracy Score**: The proportion of correctly classified instances.
-   **Confusion Matrix**: A table showing true positives, true negatives, false positives, and false negatives.
-   **Classification Report**: Provides precision, recall, F1-score, and support for each class.
-   **Cross-validation**: A 5-fold cross-validation is performed to provide a more reliable estimate of the model's performance and generalization ability.

## Results
The Logistic Regression model demonstrates a reasonable ability to predict heart disease.

*   **Accuracy**: The model achieved an accuracy of approximately **87.50%** on the test set.
*   **Cross-validation Mean Accuracy**: The mean cross-validation score was around **0.86**, indicating consistent performance across different folds of the data.
*   **Key Coefficients**: Analysis of feature coefficients revealed the impact of each variable on the prediction, highlighting important risk factors for heart disease. (For detailed coefficients, refer to the `Heart Failure Prediction Dataset.ipynb` notebook).

## Installation
To run this project, you need Python and the following libraries. You can install them using `pip`:
bash
pip install pandas numpy matplotlib seaborn scikit-learn

## Usage
1. Clone the repository (if applicable):


bash

note_add

git clone https://github.com/farzadjenab/Heart-Disease-Prediction-Model

2. Place the dataset: Ensure heart.csv is in the same directory as the Jupyter notebook.
3. Run the Jupyter Notebook: Open and run the Heart Failure Prediction Dataset.ipynb notebook using Jupyter Lab or Jupyter Notebook:

bash

jupyter notebook "Heart Failure Prediction Dataset.ipynb"

Follow the cells sequentially to execute the data loading, EDA, preprocessing, model training, and evaluation steps.

## Contributing
Contributions are welcome! If you have suggestions for improving the model, analysis, or documentation, please feel free to:

1. Fork the repository.
2. Create a new branch (git checkout -b feature/your-feature-name).
3. Make your changes.
4. Commit your changes (git commit -m 'Add some feature').
5. Push to the branch (git push origin feature/your-feature-name).
6. Open a Pull Request.

## License
This project is licensed under the MIT License.

## Contact
For any questions or inquiries, please contact:

[Farzad Moharami Jenab/ jenabfarzad@yahoo.com / https://github.com/farzadjenab ]