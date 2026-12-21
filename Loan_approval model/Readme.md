Loan Approval Prediction System
Project Overview
This minor project uses Machine Learning to predict whether a loan
application is likely to be approved based on applicant details such as
income, credit score, employment status, savings, and other financial
information.
Technologies Used
- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Google Colab / Jupyter Notebook
Project Workflow
1. Load the loan approval dataset.
2. Inspect the data and handle missing values using mean and
   most-frequent imputation.
3. Perform Exploratory Data Analysis (EDA) to understand the data,
   distributions, class balance, and outliers.
4. Encode categorical features using Label Encoding and One-Hot
   Encoding.
5. Examine feature relationships using a correlation heatmap.
6. Split the dataset into training and testing sets.
7. Scale the features using StandardScaler.
8. Train and evaluate Logistic Regression, KNN, and Gaussian Naive
   Bayes models.
9. Apply feature engineering by creating squared DTI Ratio and Credit
   Score features, then evaluate the models again.
Models Used
- Logistic Regression
- K-Nearest Neighbors (KNN)
- Gaussian Naive Bayes
The models are evaluated using accuracy, precision, recall, F1-score,
and a confusion matrix. The notebook identifies Naive Bayes as the best
model based on precision in its initial comparison.
How to Run
1. Open the notebook in Google Colab or Jupyter Notebook.
2. Upload loan_approval_data.csv when prompted.
3. Run the notebook cells in order.
4. Review the EDA visualizations and model evaluation results.
Dataset
The project requires a CSV file named loan_approval_data.csv
containing applicant and loan-related information, including the target
column Loan_Approved.
Objective
The objective is to explore how applicant and financial information can
be used to build and compare machine learning models for loan approval
prediction.