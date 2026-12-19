# Credit-Risk-analysis
the present project is the use of different modeles in order to see which one predicts best the risk, based on a database with multiple variables that seemingly affect the risk of defaulting

# Credit Risk Prediction Using Machine Learning

## Project Overview

This project focuses on developing a machine learning model to predict credit risk based on customer financial and demographic information.

Using the German Credit dataset, the objective is to classify customers into two risk categories: **Good Credit Risk** and **Bad Credit Risk**.

Several classification algorithms were implemented and evaluated. After comparing their predictive performance, the **Extra Trees Classifier** achieved the highest accuracy and was selected as the final model.

## Project Objectives

- Explore and analyse customer credit data to identify relevant patterns.
- Perform data cleaning and preprocessing.
- Investigate relationships between customer characteristics and credit risk.
- Train and evaluate multiple machine learning classification algorithms.
- Optimize model hyperparameters using GridSearchCV.
- Select and save the best-performing model for future predictions.

## Dataset

The project uses the German Credit dataset (`german_credit_data.csv`), containing customer demographic, financial and credit-related information.

The original dataset contains 1,000 observations and 10 variables, including:

| Feature | Description |
|---|---|
| Age | Customer's age |
| Sex | Customer's gender |
| Job | Employment category |
| Housing | Housing situation |
| Saving accounts | Savings account category |
| Checking account | Checking account category |
| Credit amount | Requested credit amount |
| Duration | Credit duration |
| Purpose | Purpose of the credit |
| Risk | Target variable (Good / Bad) |

After removing observations containing missing values, 522 records remained for modelling.

The final model uses eight input features. The `Purpose` variable was excluded from the selected feature set.

## Exploratory Data Analysis (EDA)

The exploratory analysis included:

- Statistical summaries and descriptive statistics.
- Missing-value and duplicate detection.
- Distribution analysis of numerical variables.
- Boxplots to examine outliers and relationships with credit risk.
- Categorical variable distribution analysis.
- Correlation analysis between numerical variables.
- Comparison of credit amounts and loan durations across risk categories.

One notable observation was that customers classified as having bad credit risk had higher average credit amounts and longer credit durations in the analysed sample.

## Data Preprocessing

The following preprocessing steps were implemented:

1. Removed observations containing missing values.
2. Removed the unnecessary index column.
3. Selected relevant features for model development.
4. Applied Label Encoding to categorical variables and the target variable.
5. Split the dataset into training and testing sets.

**Train-test split:**
- Training set: 80%
- Testing set: 20%
- Stratified sampling was used to preserve class proportions.
- Random state: 1.

## Machine Learning Models

Four classification algorithms were trained and evaluated:

- Decision Tree Classifier
- Random Forest Classifier
- Extra Trees Classifier
- XGBoost Classifier

Hyperparameter optimization was performed using `GridSearchCV` with 5-fold cross-validation and accuracy as the optimization metric.

## Model Evaluation and Results

The models were evaluated using accuracy on the held-out test set.

| Model | Accuracy |
|---|---:|
| Decision Tree | 59.05% |
| Random Forest | 65.71% |
| Extra Trees | **66.67%** |
| XGBoost | 63.81% |

### Best Model: Extra Trees Classifier

The Extra Trees Classifier achieved the highest test accuracy of **66.67%**, outperforming the other evaluated models.

The selected hyperparameters were:

```python
ExtraTreesClassifier(
    n_estimators=100,
    max_depth=None,
    min_samples_split=2,
    min_samples_leaf=2,
    class_weight="balanced",
    random_state=1
)
```


## Conclusion

This project demonstrates the application of machine learning techniques to credit risk classification, from exploratory data analysis and preprocessing to model optimization and deployment preparation.

Among the four evaluated algorithms, the Extra Trees Classifier achieved the best predictive accuracy and was selected as the final model.

The project provided practical experience in data analysis, feature preprocessing, classification algorithms, hyperparameter optimization and model deployment preparation.
