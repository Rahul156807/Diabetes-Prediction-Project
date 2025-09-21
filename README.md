# Diabetes Prediction Project

## Overview
This project is a machine learning-based solution for predicting whether a person is diabetic or not, using the Pima Indians Diabetes Dataset. The project is implemented in Python using a Jupyter Notebook and leverages the scikit-learn library for data preprocessing, model training, and evaluation.

## Dataset
- **File:** `diabetes.csv`
- **Features:**
  - Pregnancies
  - Glucose
  - BloodPressure
  - SkinThickness
  - Insulin
  - BMI
  - DiabetesPedigreeFunction
  - Age
  - Outcome (0: Non-diabetic, 1: Diabetic)

## Project Workflow
1. **Data Loading:**
   - The dataset is loaded using pandas.
2. **Exploratory Data Analysis:**
   - Data shape, summary statistics, and class distribution are explored.
3. **Data Preprocessing:**
   - Features and target variable are separated.
   - Feature scaling is performed using `StandardScaler`.
4. **Train-Test Split:**
   - The data is split into training and testing sets (80/20 split).
5. **Model Training:**
   - A Support Vector Machine (SVM) with a linear kernel is trained on the training data.
6. **Model Evaluation:**
   - Accuracy is calculated for both training and test sets.
7. **Prediction:**
   - The model predicts diabetes for new input samples.

## Requirements
- Python 3.x
- pandas
- numpy
- scikit-learn

## How to Run
1. Open `Diabetes+Prediction+Project.ipynb` in Jupyter Notebook or VS Code.
2. Run all cells sequentially to:
   - Load and preprocess the data
   - Train the SVM model
   - Evaluate accuracy
   - Make predictions for new samples

## Example Prediction
To predict for a new sample:
```python
input_sample = (5,166,72,19,175,22.7,0.6,51)
# Preprocess and predict as shown in the notebook
```

## Results
- The notebook displays accuracy scores for both training and test data.
- The model outputs whether a person is diabetic or not for a given input.

## Author
- RAHUL SHARMA

## License
This project is for educational purposes.
