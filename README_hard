Q3 — Heart Disease Classification using Linear SVM with and without PCA

Download heart.csv and place it in this folder beside DS06_Heart_Disease_SVM_PCA.ipynb. Install dependencies: "pip install numpy pandas matplotlib seaborn scikit-learn". Open and run DS06_Heart_Disease_SVM_PCA.ipynb from top to bottom.
Dataset is available at https://www.kaggle.com/datasets/johnsmith88/heart-disease-datase
The notebook checks data quality, removes duplicate records, performs EDA, selects five continuous features (age, trestbps, chol, thalach and oldpeak), and splits the data into training and testing sets using stratified sampling (80:20).
It then compares Linear SVM on the five standardized features (Model A) with Linear SVM on PCA components retaining 95% variance (Model B). 
Both pipelines use GridSearchCV with 5-fold Stratified Cross-Validation to select the best C using Average Precision.
The models are evaluated on the held-out test set using accuracy, precision, recall, F1-score, confusion matrices and Precision-Recall curves.

Main results: Original-feature SVM achieves a test accuracy of 0.71 and Average Precision of 0.81. PCA-SVM retains 5 principal components, explaining 95% of the variance, and achieves a test accuracy of 0.71 and Average Precision of 0.81.
The better-performing model based on test Average Precision is 0.81.
