# OBJECTIVE :

The primary aim of this research is to investigate the adoption of machine learning models for
accurately predicting sales in the e-commerce sector by leveraging historical data and key
performance indicators. The study focuses on forecasting sales by predicting the revenue
accrued from each individual order and aggregating these values to analyse for quarterly sales
trends over the given years. 

The secondary aim is all about comparing the performance of the different ML models for the given objective, such a way that we can make use of the model for future prediction with better accuracy.

# TOOLS & TECHNOLOGY USED :

The analysis is conducted using Python, a flexible programming language with an extensive
range of libraries for data analysis and machine learning. Pandas for data processing, NumPy
for numerical calculations, Matplotlib and Seaborn for data visualisation, and Scikit-learn for
machine learning are the essential libraries utilised.

# METHODOLOGY :

# 1. Explanatory Data Analysis:

EDA is a crucial step that involves analyzing and visualizing data to understand its key characteristics, uncover patterns, and identify relationships between variables. In this section, the below steps have been implemented.

I) Descriptive statistics on the target variable

II) Distribution & Skewness of the target variable

III) Plotting the sales pattern by Order month and year

IV) Uni-variate analysis to determine the count of different features

V) Bi-variate analysis to detect outliers and sales across regions

# 2. Data Pre-processing Steps:

The data pre-processing techniques include handling the presence of missing values,
transforming data for better understanding or readability and formatting the date time columns
correctly.

# 3. Data Engineering:

1. Cluster Sampling has been implemented to sample the data to improve the effectiveness of data
processing and modelling, without compromising model performance, provided the
sample is representative of the overall dataset. 
2. Statistical tests including Correlation and Cramer’s V matrix  have been implemented to determine the statistically significant features required for the modelling.
3. Feature engineering efforts have been implemented before developing the machine
learning models. These include encoding the significant categorical columns, normalizing the
significant numerical columns, and extracting new features by utilising the existing dataset.

# 4. Predictive Analysis:

The ML models - Linear Regression, Random Forest, and XGBoost Regressor, are chosen for their ability to handle diverse features and accurately predict sales based on the actual value. The models are trained on 80% of the data (training), followed by hyperparameter tuning using Grid Search with Cross-Validation to find the optimal set of parameters and reduce overfitting.

Subsequently, the models are evaluated on the remaining 20% of the unseen data (testing), using key evaluation metrics, including Mean Absolute Error, Root Mean Squared Error, and R-squared value to assess their predictive accuracy and reliability in forecasting quarterly sales.

# 5. Best ML Algorithm:

Based on the evaluation metrics such as MAE, RMSE, and R-squared value and the feature importance scores, Random Forest came out to be the most reliable model for quarterly sales prediction, which is proven to be robust in business perspective that help predict the future sales.

# 6. Sales Pattern:

It is observed that the three top-performing departments in terms of continuous sales growth until the fourth quarter of 2016 are, “Fan Shop”, “Apparel” and “Golf”.

# CONCLUSIONS:

1. EDA revealed that most orders are delivered late, with a success rate below 50%.
Maximum sales happened in Western Europe and Central America, and while Northern
and Southern Europe and Southeast Asia come next in terms of sales.
2. Though XG boost performed well, Random Forest model outperformed the other models across all the metrics MAE, RMSE and R2 score
3. Features such as “Order Profit Per Order”, "Order Item Discount" and “Category Name”
are identified by both models as long-term drivers of e-commerce revenue.

# RECOMMENDATIONS:

The study recommends prioritizing investment in high-performing categories, addressing
shipment delays to enhance customer satisfaction, and leveraging advanced ML models with
comprehensive feature engineering and tuning. These efforts ensure actionable insights for
business stakeholders to make informed decisions and foster sustainable growth in the
competitive e-commerce landscape.

Furthermore, the business owners should focus on customer behaviour parameters,
such as delivery ratings, purchase history, and cart abandonment rates, to better
understand preferences, enhance customer satisfaction, and directly influence future
sales.
