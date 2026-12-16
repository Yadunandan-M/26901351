Q2 — Advertising Sales Prediction using KNN Regression and OLS Linear Regression

Download Advertising.csv and place it in the same folder as DS03_Advertising_KNN_vs_OLS.ipynb. Install dependencies: "pip install numpy pandas matplotlib seaborn scikit-learn". Open and run DS03_Advertising_KNN_vs_OLS.ipynb from top to bottom.
DATASET IS AVAILABLE AT:  https://www.kaggle.com/datasets/thorgodofthunder/tvradionewspaperadvertising
The notebook checks data quality, removes duplicate records and invalid negative values, performs EDA, and creates a new feature (total_spending) by adding TV, Radio and Newspaper expenditure. It then splits the data into training and testing sets (80:20). KNN Regression uses median imputation and StandardScaler, while OLS uses median imputation without scaling. KNN evaluates k = 3, 5 and 9 using validation RMSE and selects the best k. Both models are trained on the full training set and evaluated on the held-out test set using MAE, RMSE and R². A training-mean baseline is also included for comparison, along with actual-versus-predicted plots.

Main results: KNN selects k = 5 and achieves a test MAE of 0.96, RMSE of 1.32 and R² of 0.94. OLS achieves a test MAE of 1.46, RMSE of 1.78 and R² of 0.89. The better-performing model based on test RMSE is KNN(k=5).
