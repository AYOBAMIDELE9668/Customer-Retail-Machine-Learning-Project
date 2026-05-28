# Customer-Retail-Machine-Learning-Project
Using Customer Retail Dataset to Implement and Compare Machine Learning Models

# Table of Contents

1. Introduction
2. Project Objective
3. Dataset Description
4. Technologies Used
5. Machine Learning Algorithms
6. Project Workflow
7. Data Preprocessing
8. Data Visualization
9. Model Training
10. Model Evaluation
11. Performance Comparison
12. Results and Findings
13. Learning Outcomes
14. Conclusion
15. Future Improvements
16. How to Run the Project
17. Project Structure
18. Requirements

---

# 1. Introduction

Machine Learning is one of the most important fields in Artificial Intelligence that enables computers to learn patterns from data and make intelligent decisions without being explicitly programmed.

In this project, different Machine Learning classification algorithms were implemented and compared using a customer retail dataset. The aim was to determine how different algorithms perform on the same dataset after preprocessing and feature engineering.

This project demonstrates the complete Machine Learning workflow from data loading to model evaluation and comparison.

---

# 2. Project Objective

The main objective of this project is to:

* Build multiple Machine Learning models using a customer retail dataset
* Preprocess and clean the dataset
* Encode categorical data into numerical values
* Visualize customer data using graphs
* Train Machine Learning models
* Evaluate the performance of the models
* Compare model accuracies
* Understand the strengths and weaknesses of different algorithms

---

# 3. Dataset Description

The dataset used in this project is a customer retail dataset containing customer purchase information.

## Features Used

| Feature   | Description                  |
| --------- | ---------------------------- |
| Quantity  | Number of products purchased |
| UnitPrice | Price of each product        |
| Country   | Country of the customer      |

---

# 4. Technologies Used

The following technologies and libraries were used in this project:

## Programming Language

* Python

## Development Environment

* Google Colab

## Python Libraries

| Library      | Purpose                                    |
| ------------ | ------------------------------------------ |
| Pandas       | Data manipulation and analysis             |
| NumPy        | Numerical computations                     |
| Matplotlib   | Data visualization                         |
| Scikit-learn | Machine Learning algorithms and evaluation |

---

# 5. Machine Learning Algorithms

The following Machine Learning algorithms were implemented and compared:

## 1. Logistic Regression

Logistic Regression is a supervised Machine Learning algorithm mainly used for classification problems. It predicts the probability of a class label.

### Advantages

* Simple and easy to implement
* Fast training
* Works well on linearly separable data

---

## 2. Decision Tree Classifier

Decision Tree is a tree-based supervised learning algorithm that splits data into branches based on feature conditions.

### Advantages

* Easy to understand
* Handles nonlinear relationships
* Requires little preprocessing

---

## 3. K-Nearest Neighbors (KNN)

KNN is an instance-based learning algorithm that classifies data based on the nearest neighboring data points.

### Advantages

* Simple algorithm
* Effective for small datasets
* No training phase required

---

# 6. Project Workflow

The project followed these steps:

1. Import required libraries
2. Load dataset
3. Explore dataset
4. Handle missing values
5. Select required features
6. Encode categorical variables
7. Visualize dataset
8. Split dataset into training and testing sets
9. Train Machine Learning models
10. Make predictions
11. Evaluate models
12. Compare performances
13. Draw conclusions

---

# 7. Data Preprocessing

Data preprocessing is an important stage in Machine Learning because raw datasets often contain missing values and categorical data.

## Handling Missing Values

Missing values were removed using:

```python
df = df.dropna()
```

This ensures that the dataset contains only complete records.

---

## Encoding Categorical Data

Machine Learning models cannot process text data directly.

The `Country` column was converted into numerical values using `LabelEncoder`.

Example:

| Country | Encoded Value |
| ------- | ------------- |
| UK      | 0             |
| France  | 1             |
| Germany | 2             |

Encoding was performed using:

```python
from sklearn.preprocessing import LabelEncoder

le = LabelEncoder()

df['CountryEncoded'] = le.fit_transform(df['Country'])
```

---

# 8. Data Visualization

Data visualization helps understand the dataset and identify patterns.

## Customer Distribution Graph

A bar chart was used to visualize the top customer countries.

### Visualization Purpose

* Identify countries with highest transactions
* Understand customer distribution
* Detect imbalances in the dataset

### Visualization Tool

* Matplotlib

Example:

```python
country_counts.plot(kind='bar')
```

---

# 9. Model Training

The dataset was divided into:

* Training Data (80%)
* Testing Data (20%)

Using:

```python
train_test_split()
```

---

## Features and Target Variable

### Features (X)

* Quantity
* UnitPrice

### Target Variable (y)

* CountryEncoded

---

# 10. Model Evaluation

The models were evaluated using the following metrics:

## 1. Accuracy Score

Accuracy measures how many predictions were correct.

Formula:

[
Accuracy = \frac{Correct Predictions}{Total Predictions}
]

Higher accuracy indicates better performance.

---

## 2. Confusion Matrix

A confusion matrix shows:

* Correct predictions
* Incorrect predictions
* Classification performance for each class

Example:

| Actual / Predicted | Positive | Negative |
| ------------------ | -------- | -------- |
| Positive           | TP       | FN       |
| Negative           | FP       | TN       |

---

## 3. Classification Report

The classification report provides:

* Precision
* Recall
* F1-score
* Support

This gives more detailed evaluation information.

---

# 11. Performance Comparison

After training all models, their accuracy scores were compared using a bar chart.

## Compared Models

* Logistic Regression:0.8802
* Decision Tree:0.8824
* KNN:0.8556

The comparison graph helps determine the best-performing algorithm.

Example:

```python
plt.bar(models, accuracies)
```

---

# 12. Results and Findings

The project successfully demonstrated how different Machine Learning models perform on the same dataset.

## Key Findings

* Different algorithms produce different accuracy scores
* Preprocessing significantly affects model performance
* Visualization helps understand dataset structure
* Model evaluation is important for selecting the best algorithm

---

# 13. Learning Outcomes

After completing this project, the following concepts were understood:

* Complete Machine Learning workflow
* Supervised learning techniques
* Data preprocessing methods
* Feature engineering
* Label encoding
* Model training and testing
* Model evaluation metrics
* Data visualization
* Algorithm comparison

---

# 14. Conclusion

This project demonstrated the implementation and comparison of multiple Machine Learning classification algorithms using a customer retail dataset.

The project covered all important Machine Learning stages including:

* Data cleaning
* Data preprocessing
* Feature selection
* Model training
* Prediction
* Evaluation
* Performance comparison

The project also showed that no single algorithm performs best in every situation. Performance depends on:

* Dataset quality
* Feature selection
* Parameter tuning
* Data distribution

Therefore, model comparison is essential in Machine Learning project.

# Author

**Name:** Your Anyasi Ayobamidele Peace
**Project Type:** Machine Learning Classification Project
**Environment:** Google Colab
**Language:** Python
