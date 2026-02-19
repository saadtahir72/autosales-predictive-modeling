Automobile Sales: Predictive Machine Learning Modeling
Project Overview
This project transitions from traditional data exploration to predictive analytics. Using a historical dataset of automobile sales, I implemented Machine Learning models to understand the underlying factors that influence sales prices and to automate the classification of order outcomes.

Objectives
Develop a regression pipeline to predict sales prices based on quantity, MSRP, and product line.

Implement classification algorithms to identify high-value transactions.

Evaluate model performance using industry-standard metrics like Mean Absolute Error (MAE) and Accuracy.


Getty Images
Machine Learning Pipeline
Feature Engineering: Transformed categorical variables (Product Line, Status, Country) into numerical formats using One-Hot Encoding and Label Encoding.

Data Scaling: Applied standardization to numerical features to ensure that variables like 'Quantity' and 'Price' are treated with equal importance by the algorithms.

Model Selection: Compared multiple algorithms including:

Linear Regression: For baseline price prediction.

Decision Trees: To understand non-linear relationships in the sales data.

Random Forest: To improve prediction accuracy through ensemble learning.

Key Technical Achievements
Predictive Accuracy: Achieved a low error rate in price prediction, allowing for better inventory and pricing strategies.

Feature Importance: Identified that 'MSRP' and 'Product Line' are the strongest predictors of the final sale price, more so than geographic location.

Scalable Code: Built a modular pipeline in Python that can easily be updated with new sales data for future forecasting.

Tech Stack
Scikit-Learn: For model building, data splitting (train/test), and evaluation.

Pandas & NumPy: For complex data transformation and matrix operations.

Matplotlib & Seaborn: To visualize model residuals and feature importance.

How to Use
Open machine_learning_Autosales_analysis_EDA_saad_tahir_.ipynb in this repository.

Click "Open in Colab" to see the model training process.

The notebook includes sections on data preprocessing, model training, and a final comparison of results.
