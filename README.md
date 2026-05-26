# ShopSmart – E-commerce Revenue Prediction

## Overview

ShopSmart is a Machine Learning project that predicts whether an e-commerce visitor is likely to generate revenue based on their browsing behavior and session details. The project uses data preprocessing, visualization, and a Decision Tree Classifier to analyze customer activity and improve prediction accuracy.

This project demonstrates the complete ML workflow including:

* Data preprocessing
* Data visualization
* Feature encoding
* Model training
* Hyperparameter tuning
* Model evaluation

---

## Features

* 📊 Data analysis and visualization using Seaborn and Matplotlib
* 🧹 Data preprocessing and handling categorical values
* 🤖 Revenue prediction using Decision Tree Classifier
* 📈 Accuracy, Precision, and F1 Score evaluation
* 🌳 Cost Complexity Pruning for optimized model performance

---

## Technologies Used

* Python
* NumPy
* Pandas
* Matplotlib
* Seaborn
* Scikit-learn
* Jupyter Notebook

---

## Dataset

The project uses an e-commerce dataset containing visitor session information such as:

* Month
* Visitor Type
* Weekend activity
* Page visits
* Session duration
* Revenue status

Dataset file used:

```bash
 ecommerce_data.csv
```

---

## Project Workflow

### 1. Import Libraries

Essential Python libraries are imported for data processing, visualization, and machine learning.

### 2. Load Dataset

The dataset is loaded using Pandas.

### 3. Data Preprocessing

* Checked missing values
* Encoded categorical features using LabelEncoder
* Prepared feature and target variables

### 4. Data Visualization

Bar plots and visual analysis were performed to understand revenue trends.

### 5. Model Training

A Decision Tree Classifier was trained using:

* Train-test split
* Cost Complexity Pruning
* Hyperparameter tuning

### 6. Model Evaluation

The model performance was evaluated using:

* Accuracy Score
* Precision Score
* F1 Score

---


## Model Used

### Decision Tree Classifier

The project uses a Decision Tree Classifier with:

* Max Depth optimization
* Minimum sample split tuning
* CCP Alpha pruning

---

## Evaluation Metrics

The following metrics were used to measure model performance:

| Metric    | Purpose                                 |
| --------- | --------------------------------------- |
| Accuracy  | Measures overall prediction correctness |
| Precision | Measures positive prediction quality    |
| F1 Score  | Balances precision and recall           |

---

## Future Improvements

* Add more advanced ML models
* Deploy using Flask or Streamlit
* Add real-time prediction interface
* Improve feature engineering
* Perform cross-validation

---


## Author

Developed as a Machine Learning project for learning predictive analytics and e-commerce customer behavior analysis.

---

