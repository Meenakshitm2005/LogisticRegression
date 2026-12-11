# Customer Churn Prediction Using PyTorch Logistic Regression

## 📌 Project Overview

This project uses **Logistic Regression with PyTorch** to predict whether a bank customer is likely to leave the bank (customer churn).

The model is trained using customer information such as age, country, credit score, gender, number of products, and tenure.

The main objective is to build a classification model and evaluate its performance using different evaluation metrics.

## 🎯 Objectives

- Understand Logistic Regression.
- Perform data preprocessing and feature scaling.
- Build a Logistic Regression model using PyTorch.
- Train the model using customer churn data.
- Evaluate the model using classification metrics.
- Visualize training loss and the confusion matrix.

## 📂 Dataset

**Dataset:** Bank Customer Churn Dataset

- Total records: 600
- Total columns: 8
- Target variable: `churn`

### Features

| Feature | Description |
|---|---|
| ID | Customer identification |
| age | Customer age |
| country | Customer country |
| credit_score | Customer credit score |
| gender | Customer gender |
| products_number | Number of bank products |
| tenure | Customer relationship duration |
| churn | Whether the customer left the bank |

## 🛠️ Technologies Used

- Python
- PyTorch
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Google Colab

## ⚙️ Implementation Steps

1. Load the customer churn dataset.
2. Separate input features and target variable.
3. Remove the unnecessary ID column.
4. Encode categorical country data using one-hot encoding.
5. Split the dataset into training (80%) and testing (20%) sets.
6. Apply StandardScaler for numerical feature scaling.
7. Convert the data into PyTorch tensors.
8. Build the Logistic Regression model using `nn.Linear()`.
9. Train the model using Stochastic Gradient Descent (SGD).
10. Generate predictions on the test dataset.
11. Evaluate the model using classification metrics.
12. Visualize the training loss and confusion matrix.

## 📊 Model Performance

The final model achieved the following results:

| Evaluation Metric | Score |
|---|---:|
| Accuracy | 73.33% |
| Precision (Churn) | 77% |
| Recall (Churn) | 67% |
| F1-Score (Churn) | 71% |

### Confusion Matrix

| | Predicted No Churn | Predicted Churn |
|---|---:|---:|
| Actual No Churn | 48 | 12 |
| Actual Churn | 20 | 40 |

## 📈 Visualizations

The project includes:

- Training Loss Graph
- Confusion Matrix Heatmap

These visualizations help understand model training and prediction performance.

## 🚀 How to Run

1. Open the notebook using Google Colab.
2. Upload the `bank_churn.csv` dataset.
3. Run the notebook cells sequentially.
4. Observe the training process and evaluation results.

## 📁 Project Structure

```text
cl-ai-logistic-regression/
│
├── bank_churn.csv
├── logistic_regression.ipynb
├── course_completion.png
└── README.md
```

*Adjust the filenames above to match the files you actually upload.*

## 📚 Learning Outcome

Through this project, I gained practical experience in:

- Understanding Logistic Regression.
- Implementing a classification model using PyTorch.
- Data preprocessing and feature scaling.
- Model training and evaluation.
- Visualizing machine learning results.

---

**Course:** Classification with PyTorch  
**Platform:** CognitiveClass.ai

**Project:** Customer Churn Prediction using Logistic Regression
