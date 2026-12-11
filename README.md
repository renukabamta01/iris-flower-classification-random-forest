## iris-flower-classification-random-forest

## Project Overview

This project uses a **Random Forest Classifier** to predict Iris flower species based on their physical measurements.

The model classifies flowers into three species: Setosa, Versicolor, and Virginica using four input features.

## Dataset

The Iris dataset is loaded directly from Scikit-learn.

- **Source:** Scikit-learn
- **Total Records:** 150
- **Input Features:** 4
- **Target Classes:** 3

### Input Features
- Sepal Length
- Sepal Width
- Petal Length
- Petal Width

### Target Variable
- Flower Species (Setosa, Versicolor, Virginica)

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow

1. Import required libraries.
2. Load the Iris dataset and convert it into a Pandas DataFrame.
3. Perform Exploratory Data Analysis (EDA).
4. Check missing values and duplicate records.
5. Select independent and dependent variables.
6. Split the dataset into training and testing sets (80:20).
7. Build a Random Forest Classification model.
8. Predict flower species.
9. Evaluate the model using Accuracy, Confusion Matrix, Precision, Recall and F1-score.
10. Experiment with different hyperparameter configurations.

## Model Building

Random Forest is an ensemble learning algorithm that combines multiple Decision Trees to make predictions.

The following hyperparameters were experimented with:

- `n_estimators`
- `max_depth`
- `criterion`
- `random_state`

## Model Performance

Different Random Forest configurations were compared:

| Model | Training Accuracy | Testing Accuracy |
|---|---:|---:|
| RF_50 | 100% | 90% |
| RF_100 | 100% | 90% |
| RF_200 | 100% | 90% |
| RF_Depth_3 | 98.33% | **96.67%** |
| RF_Depth_5 | 100% | 93.33% |

### Best Observed Configuration

- Algorithm: Random Forest Classifier
- Number of Trees: 100
- Maximum Depth: 3
- Criterion: Gini
- Random State: 42
- Training Accuracy: 98.33%
- Testing Accuracy: 96.67%

## Key Learnings

- Understanding Random Forest and Ensemble Learning.
- Understanding Bootstrap Sampling and Random Feature Selection.
- Learning how multiple Decision Trees work together.
- Understanding the role of hyperparameters.
- Identifying and controlling overfitting.
- Evaluating classification models using different performance metrics.

## Conclusion

The Random Forest Classifier successfully classified Iris flower species using their physical measurements.

After experimenting with different hyperparameter configurations, the model with 100 estimators and a maximum depth of 3 achieved the highest testing accuracy of 96.67% among the configurations evaluated.

This project helped develop practical understanding of Random Forest, Decision Trees, model evaluation and hyperparameter experimentation.
