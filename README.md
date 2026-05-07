# Student Performance Prediction System

## Overview

This project is a Machine Learning based Student Performance Prediction System developed using Python and Scikit-learn. The objective of this project is to analyze student-related data and predict student academic performance based on different factors such as study hours, attendance, previous scores, parental education, and other academic indicators.

This project demonstrates a complete Machine Learning pipeline including:

* Data collection and preprocessing
* Exploratory Data Analysis (EDA)
* Data visualization
* Feature encoding and scaling
* Model training and testing
* Accuracy evaluation
* Prediction using new input data

The project is ideal for:

* Machine Learning beginners
* College mini/major projects
* Resume projects
* Academic presentations
* GitHub portfolio projects

---

# Features

* Clean and preprocess student dataset
* Handle missing and categorical values
* Visualize student performance trends
* Train multiple Machine Learning models
* Compare model performances
* Predict student performance using input data
* Beginner-friendly implementation

---

# Technologies Used

## Programming Language

* Python

## Libraries

* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

---

# Machine Learning Models Used

The following Machine Learning algorithms were used:

1. Linear Regression
2. Logistic Regression
3. Decision Tree Regressor
4. Random Forest Regressor
5. Support Vector Machine (SVM)

---

# Dataset Information

The dataset contains information related to student academic performance.

## Example Features

| Feature                    | Description                 |
| -------------------------- | --------------------------- |
| Hours_Studied              | Number of study hours       |
| Attendance                 | Attendance percentage       |
| Previous_Scores            | Previous exam scores        |
| Sleep_Hours                | Daily sleep duration        |
| Extracurricular_Activities | Participation in activities |
| Performance_Index          | Final performance score     |

---

# Project Workflow

## 1. Import Dataset

The dataset is loaded using Pandas.

```python
import pandas as pd

data = pd.read_csv('student_performance.csv')
```

---

## 2. Data Preprocessing

Data cleaning and transformation are performed.

Tasks performed:

* Removing missing values
* Encoding categorical variables
* Checking duplicates
* Data normalization

Example:

```python
from sklearn.preprocessing import LabelEncoder
```

---

## 3. Exploratory Data Analysis (EDA)

Graphs and visualizations are created to understand student performance patterns.

Visualizations used:

* Heatmaps
* Histograms
* Boxplots
* Scatter plots
* Correlation matrix

---

## 4. Feature Selection

Important input features are selected for training.

Example:

```python
X = data.drop('Performance_Index', axis=1)
y = data['Performance_Index']
```

---

## 5. Train-Test Split

Dataset is divided into training and testing datasets.

```python
from sklearn.model_selection import train_test_split
```

---

## 6. Feature Scaling

Numerical values are standardized using StandardScaler.

```python
from sklearn.preprocessing import StandardScaler
```

---

## 7. Model Training

Multiple Machine Learning models are trained using the training dataset.

---

## 8. Model Evaluation

Performance metrics are used to evaluate model accuracy.

Metrics used:

* Accuracy Score
* Mean Absolute Error (MAE)
* Mean Squared Error (MSE)
* R² Score

---

## 9. Prediction

The trained model predicts student performance for new input data.

Example:

```python
new_data = [[5, 85, 78, 7, 1]]
prediction = model.predict(new_data)
```

---

# Project Structure

```bash
Student-Performance-Prediction/
│
├── Student_performance.ipynb
├── student_performance.csv
├── README.md
└── requirements.txt
```

---

# Installation

## Clone Repository

```bash
git clone https://github.com/your-username/Student-Performance-Prediction.git
```

## Navigate to Project Folder

```bash
cd Student-Performance-Prediction
```

## Install Required Libraries

```bash
pip install -r requirements.txt
```

---

# Requirements

Create a `requirements.txt` file with:

```txt
pandas
numpy
matplotlib
seaborn
scikit-learn
```

---

# How to Run

1. Open Jupyter Notebook or Google Colab
2. Upload the dataset and notebook
3. Run all notebook cells sequentially
4. Train Machine Learning models
5. Compare model performances
6. Test prediction using custom inputs

---

# Sample Output

Example model performance:

```txt
Linear Regression      : 91%
Decision Tree          : 87%
Random Forest          : 94%
Support Vector Machine : 89%
```

(Note: Results may vary depending on dataset split and preprocessing.)

---

# Future Improvements

* Build web app using Flask or Streamlit
* Deploy model online
* Add real-time student dashboard
* Improve model optimization
* Use deep learning techniques
* Add more real-world educational datasets

---

# Learning Outcomes

Through this project, you can learn:

* Data preprocessing
* Data visualization techniques
* Machine Learning workflow
* Feature engineering
* Regression and classification models
* Model evaluation techniques
* Prediction systems

---

# Conclusion

This project demonstrates how Machine Learning can be applied in the education domain to analyze and predict student academic performance. By comparing multiple Machine Learning models, the system helps identify patterns affecting student success and provides insights for improving educational outcomes.

The project is practical, beginner-friendly, and useful for understanding real-world Machine Learning applications.

---

# Author

Developed as a Machine Learning project using Python and Scikit-learn.
