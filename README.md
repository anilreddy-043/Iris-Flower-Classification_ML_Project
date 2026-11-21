# Iris Flower Classification 🌸

## Project Overview

This project focuses on classifying Iris flowers into three different species using **Machine Learning with Python**. The classification is performed using the measurements of the flower's sepal and petal dimensions.

The project uses **Logistic Regression** to predict the species of an Iris flower based on four numerical features.

## Dataset

The dataset contains **150 records** and the following columns:

* `Id`
* `SepalLengthCm`
* `SepalWidthCm`
* `PetalLengthCm`
* `PetalWidthCm`
* `Species`

The target variable contains three classes:

* Iris-setosa
* Iris-versicolor
* Iris-virginica

The notebook confirms that all 150 records contain non-null values and there are no duplicate rows.

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Jupyter Notebook

## Machine Learning Workflow

The project follows these steps:

1. Import required libraries
2. Load the Iris dataset
3. Explore the dataset
4. Check data types and missing values
5. Check for duplicate records
6. Select input features and target variable
7. Split the dataset into training and testing sets
8. Create the Logistic Regression model
9. Train the model
10. Make predictions
11. Evaluate model accuracy
12. Generate a classification report
13. Generate a confusion matrix


## Results

The Logistic Regression model performed well on the Iris classification task, achieving **96.67% test accuracy**.

The model correctly identifies all tested `Iris-setosa` and `Iris-virginica` samples, while one `Iris-versicolor` sample was misclassified.

