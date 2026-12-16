Q1 — Breast Cancer Diagnosis using Linear SVM

Download the Breast Cancer Wisconsin (Diagnostic) dataset ("data.csv") from Kaggle and place it in the same folder as "easy.ipynb". Install dependencies: "pip install numpy pandas matplotlib seaborn scikit-learn". Open and run "easy.ipynb" from top to bottom.
Dataset is available here: https://www.kaggle.com/datasets/uciml/breast-cancer-wisconsin-data .
The notebook checks data quality, removes identifier and empty columns, checks duplicate records and missing values, and performs EDA using target distribution plots, univariate histograms, pairplots and a correlation heatmap.
It selects the 10 mean measurement features as predictors and encodes diagnosis as Benign (0) and Malignant (1). The data is split into training and testing sets (80:20) using stratification. 
StandardScaler and Linear SVM (C = 1.0, max_iter = 10000) are implemented using a Pipeline to prevent data leakage. The model is evaluated on the held-out test set using a confusion matrix, accuracy, precision, recall, F1-score and ROC-AUC. 
Finally, the three features with the largest absolute SVM coefficients are ranked and visualized.

Main results: The Linear SVM achieves a test accuracy of 0.92, precision of 0.88, recall of 0.92, F1-score of 0.9 and ROC-AUC of 0.98. The three features with the largest absolute coefficients are area_mean, concave_points_mean, texture_mean.
