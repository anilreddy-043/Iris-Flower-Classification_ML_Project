# 🌸 Iris Flower Classification | Machine Learning Project

## 📌 Project Overview

The **Iris Flower Classification** project is a beginner-friendly Machine Learning project that predicts the species of an Iris flower based on its physical measurements.

This project uses the famous **Iris Dataset** and applies classification algorithms to identify three different Iris flower species.

The main objective is to understand the complete Machine Learning workflow, including data preprocessing, exploratory data analysis, model training, prediction, and evaluation.

## 🎯 Project Objectives

- Understand and explore the Iris dataset.
- Perform data cleaning and preprocessing.
- Analyze relationships between flower measurements.
- Build Machine Learning classification models.
- Predict Iris flower species accurately.
- Evaluate model performance using different metrics.

## 📊 Dataset Information

The Iris dataset contains **150 observations** and **5 columns**.

| Feature | Description |
|---|---|
| Sepal Length | Length of the sepal in cm |
| Sepal Width | Width of the sepal in cm |
| Petal Length | Length of the petal in cm |
| Petal Width | Width of the petal in cm |
| Species | Target flower category |

### 🌺 Target Classes

The model classifies flowers into three species:

1. Iris Setosa
2. Iris Versicolor
3. Iris Virginica

## 🛠️ Technologies & Libraries Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## ⚙️ Machine Learning Workflow

1. Import required libraries.
2. Load the Iris dataset.
3. Perform Exploratory Data Analysis (EDA).
4. Check missing values and duplicates.
5. Visualize flower measurements.
6. Split data into training and testing sets.
7. Train classification models.
8. Make predictions.
9. Evaluate model performance.

## 🤖 Machine Learning Algorithms

The following algorithms can be implemented:

- Logistic Regression
- K-Nearest Neighbors (KNN)
- Decision Tree Classifier
- Random Forest Classifier
- Support Vector Machine (SVM)

## Features

The following four features are used for prediction:

* Sepal Length
* Sepal Width
* Petal Length
* Petal Width

The `Species` column is used as the target variable.

## Train-Test Split

The dataset is divided into:

* **80% Training Data**
* **20% Testing Data**

The split uses `random_state=42` and stratification based on the target classes.

### Logistic Regression

The project uses Logistic Regression for multiclass classification.

```python
from sklearn.linear_model import LogisticRegression

model = LogisticRegression(max_iter=200)
model.fit(X_train, y_train)
```

The trained model is then used to predict the species of flowers in the test dataset.

## Model Evaluation

The model achieved:

**Accuracy: 96.67%**

The test set contains 30 observations.

### Classification Report

| Class           | Precision | Recall | F1-Score |
| --------------- | --------: | -----: | -------: |
| Iris-setosa     |      1.00 |   1.00 |     1.00 |
| Iris-versicolor |      1.00 |   0.90 |     0.95 |
| Iris-virginica  |      0.91 |   1.00 |     0.95 |

Overall accuracy is approximately **97%** on the test set.

### Confusion Matrix

```text
[[10  0  0]
 [ 0  9  1]
 [ 0  0 10]]
```

The confusion matrix shows that most test samples were correctly classified, with only one `Iris-versicolor` sample classified differently.


## 📈 Model Evaluation

Model performance can be evaluated using:

- Accuracy Score
- Confusion Matrix
- Classification Report
- Precision
- Recall
- F1-Score

## 📂 Project Structure

```text
Iris-Flower-Classification/
│
├── Iris_Flower_Classification.ipynb
├── iris.csv
├── README.md
└── requirements.txt
```

*Note: Adjust filenames according to your actual project files.*

## 🚀 Installation & Usage

### Step 1: Clone the Repository

```bash
git clone https://github.com/anilreddy-043/Iris-Flower-Classification.git
```

### Step 2: Navigate to the Project Folder

```bash
cd Iris-Flower-Classification
```

### Step 3: Install Required Libraries

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

### Step 4: Run Jupyter Notebook

```bash
jupyter notebook
```

Open the notebook and execute the cells.

## 🔍 Expected Outcome

The trained Machine Learning model predicts the Iris flower species based on four input features:

- Sepal Length
- Sepal Width
- Petal Length
- Petal Width

The model learns patterns from the training dataset and predicts whether a flower belongs to Setosa, Versicolor, or Virginica.

## 💡 Key Learnings

- Understanding supervised Machine Learning.
- Working with classification algorithms.
- Performing Exploratory Data Analysis.
- Data visualization using Python.
- Training and testing ML models.
- Evaluating classification performance.

## 👨‍💻 Author

**SEELAM ANIL REDDY**

Aspiring Data Scientist | Python Developer | Machine Learning Enthusiast

🔗 **GitHub:** [anilreddy-043](https://github.com/anilreddy-043)

🔗 **LinkedIn:** [Anil Reddy](https://www.linkedin.com/in/anil-reddy-seelam/)

## ⭐ Support

If you find this project useful, please give this repository a ⭐ on GitHub!

---

**#Python #MachineLearning #DataScience #IrisClassification #ScikitLearn #ArtificialIntelligence**
