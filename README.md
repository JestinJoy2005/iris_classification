# Iris Flower Classification using Logistic Regression

## Project Overview

The Iris Flower Classification Project is a supervised machine learning task that predicts the species of an Iris flower (Setosa, Versicolor, or Virginica) based on its sepal and petal dimensions.
This project demonstrates a complete machine learning workflow including data exploration, preprocessing, visualization, model training, and evaluation using Logistic Regression.

---

## Workflow

### 1. Data Loading

* The Iris dataset is loaded using `sklearn.datasets.load_iris()`.
* It contains 150 samples with 4 numerical features: sepal length, sepal width, petal length, and petal width.

### 2. Exploratory Data Analysis (EDA)

* Seaborn pairplot is used to visualize relationships between features and species.
* A correlation heatmap is generated to analyze dependencies among features.

### 3. Data Preprocessing

* The dataset is split into training (80%) and testing (20%) sets using `train_test_split`.
* Features are standardized using `StandardScaler` to normalize the data and improve model performance.

### 4. Model Building

* Logistic Regression, a linear classification algorithm, is trained on the scaled training data.
* The model maps input features to probabilities for each flower species.

### 5. Model Evaluation

* Predictions are made on the test set and evaluated using:

  * Confusion Matrix
  * Classification Report (Precision, Recall, F1-Score)
  * Accuracy Score

## Techniques Used

* Supervised Learning (Classification)
* Feature Scaling (Standardization)
* Model Evaluation Metrics (Confusion Matrix, F1-Score, Accuracy)
* Data Visualization (Pairplot, Heatmap)

## Libraries and Tools

| Library      | Purpose                                                    |
| ------------ | ---------------------------------------------------------- |
| NumPy        | Numerical computation                                      |
| Pandas       | Data manipulation and analysis                             |
| Seaborn      | Statistical data visualization                             |
| Matplotlib   | Plotting and charting                                      |
| Scikit-learn | Machine learning algorithms, preprocessing, and evaluation |

## Results

* The Logistic Regression model achieved high accuracy in classifying all three Iris species.
* Visualizations confirmed clear separation among the classes based on petal and sepal features.

## Future Enhancements

* Compare performance with models such as KNN, SVM, and Random Forest.
* Deploy the model using Streamlit or Flask for real-time predictions.
