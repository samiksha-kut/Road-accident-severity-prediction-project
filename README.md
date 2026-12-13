# Road-accident-severity-prediction-project [Using Machine Learning]
**Overview :**

An end-to-end machine learning project that analyzes road accident data and predicts accident severity using Machine learning classification algorithms. <br>
The project uses accident-related information such as driver characteristics, road conditions, weather conditions, collision types and causes of accidents to predict the severity level. <br>
Two classification algorithms: Logistic Regression and Random Forest are implemented and compared to understand their performance. 

**Problem Statement :**

Road accidents are a major concern, and understanding the factors associated with accident severity can help in studying accident patterns. <br>
The objective of this project is to develop a Machine Learning classification model that predicts accident severity based on selected accident-related features. 

The target variable has three categories: 
* Slight Injury 
* Serious Injury 
* Fatal Injury 

**Dataset :**

Dataset name: RTA Dataset <br>
File name: RTA Dataset.csv <br>
Total records: 12,316 <br>
Total columns: 32 <br>
Target variable: Accident_severity <br>
Dataset source: https://www.kaggle.com/datasets/s3programmer/road-accident-severity-in-india/data <br>
The dataset contains information about drivers, vehicles, road conditions, weather conditions, accident causes and accident severity.
The CSV file is included in this repository.

**Technologies and Libraries Used :** 

~ Programming Language: Python <br>
~ Libraries
1. Pandas – Data manipulation and analysis.
2. NumPy – Numerical operations.
3. Matplotlib – Data visualization.
4. Seaborn – Statistical data visualization.
5. Scikit-learn – Data preprocessing, model training and evaluation. <br>
~ Development Environment: Jupyter Notebook

**Data Preprocessing :**

The following preprocessing steps were performed:
1) Data Loading: Loaded the dataset using Pandas.
2) Data Inspection: Examined dataset dimensions, column information and data types.
3) Exploratory Data Analysis: Studied accident severity distribution and accident causes using visualizations.
4) Missing Value Handling: Replaced missing values in categorical columns with "Unknown".
5) Time Conversion: Converted the accident time into an hour value.
6) Feature Selection: Selected 11 relevant features for model training.
7) Categorical Encoding: Used OneHotEncoder to convert categorical variables into numerical representations.
8) Train-Test Split: Divided the dataset into 80% training data and 20% testing data using stratified sampling.

**Machine Learning Algorithms :**
Two classification algorithms were implemented: <br>
a) **Logistic Regression** 

Logistic Regression is a supervised classification algorithm used to predict categorical outcomes.
It was implemented using Scikit-learn with class balancing enabled.

b) **Random Forest Classifier** 

Random Forest is an ensemble learning algorithm that combines multiple decision trees to generate predictions.
The model was implemented with 200 estimators and class balancing enabled.

Both algorithms were implemented using Scikit-learn Pipelines and compared on the same test dataset.

**Evaluation Metrics :**

The models were evaluated using the following metrics: <br>
~ Accuracy: Measures the overall proportion of correct predictions. <br>
~ Precision: Measures how many predicted instances of a class were correct. <br>
~ Recall: Measures how many actual instances of a class were correctly identified. <br>
~ F1-score: Combines precision and recall into a single metric. <br>
~ Confusion Matrix: Shows the comparison between actual and predicted classes.

**Model Results :**

The following results were obtained from the current notebook execution: <br>
<pre>Evaluation Metric          Logistic Regression            Random Forest 
Accuracy                       49.43%                        80.40%  

Weighted Precision              76.83%                        74.47%

Weighted Recall                 49.43%                        80.40%

Weighted F1-score               58.37%                        76.93%

Macro F1-score                   31%                           36% </pre>

Based on these results, Random Forest achieved higher overall accuracy and weighted F1-score than Logistic Regression.

**Conclusion :**

This project provided practical experience in implementing a complete Machine Learning classification workflow, including data inspection, preprocessing, exploratory data analysis, model training and evaluation.

Random Forest performed better than Logistic Regression on the overall evaluation metrics in the current experiment. 
However, the dataset has an imbalanced class distribution, which affects the models' ability to identify serious and fatal accidents. <br>
Further improvements can include experimenting with class imbalance handling techniques, feature engineering, hyperparameter tuning and cross-validation.
This project is an educational Machine Learning implementation and is not intended for real-world accident severity assessment.

**Future Improvements :**

* Improve the prediction of minority accident severity classes.
* Experiment with additional classification algorithms.
* Perform hyperparameter tuning.
* Apply cross-validation for more robust evaluation.
* Explore additional relevant features.
