# Customer-Transaction-Prediction
The project is completed analysis by the all the codes 
The aim of this project is to predict which bank customers will make a transaction in the future. This helps the bank focus its marketing on the customers who are most likely to respond.

The dataset used has 13,199 customer records with 200 anonymised numerical features, an ID column and a target column. The target is 1 if the customer made a transaction and 0 if not. Only 9.83% of customers made a transaction, so the data is highly imbalanced.

During data analysis, I checked for missing values and duplicates, studied the class distribution, examined feature correlations and looked for outliers. I found 169 missing values and no duplicate rows. The features have very little correlation with each other, and outliers have little effect on the target.

The data was split into training (60%), validation (20%) and test (20%) sets. I trained Logistic Regression, Naive Bayes, Decision Tree, Random Forest and LightGBM models. Missing values were filled with the median for Logistic Regression and Naive Bayes.

Since the data is imbalanced, I mainly compared the models using ROC-AUC. Naive Bayes performed best, with a validation score of 0.871. After setting the decision threshold to 0.30, it achieved a test ROC-AUC of 0.877, with precision and recall of about 56% for customers who made a transaction.

The results show that by contacting only the top 10% of customers ranked by the model, the bank can reach about 57% of likely buyers in the test data. The final model was saved so that it can be used to make predictions for new customers.
