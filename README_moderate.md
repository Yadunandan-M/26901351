Q2 — Advertising Sales Prediction using KNN Regression and OLS Linear Regression

Download Advertising.csv and place it in the same folder as DS03_Advertising_KNN_vs_OLS.ipynb. Install dependencies: "pip install numpy pandas matplotlib seaborn scikit-learn". Open and run DS03_Advertising_KNN_vs_OLS.ipynb from top to bottom.

The notebook checks data quality, removes duplicate records and invalid negative values, performs EDA, and creates a new feature (total_spending) by adding TV, Radio and Newspaper expenditure. It then splits the data into training and testing sets (80:20). KNN Regression uses median imputation and StandardScaler, while OLS uses median imputation without scaling. KNN evaluates k = 3, 5 and 9 using validation RMSE and selects the best k. Both models are trained on the full training set and evaluated on the held-out test set using MAE, RMSE and R². A training-mean baseline is also included for comparison, along with actual-versus-predicted plots.

Main results: KNN selects k = _ and achieves a test MAE of _, RMSE of _ and R² of _. OLS achieves a test MAE of _, RMSE of _ and R² of _. The better-performing model based on test RMSE is _.
