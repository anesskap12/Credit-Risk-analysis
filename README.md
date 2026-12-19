# Credit-Risk-analysis
the present project is the use of different modeles in order to see which one predicts best the risk, based on a database with multiple variables that seemingly affect the risk of defaulting

# Credit Risk Prediction Using Machine Learning

## Project Overview

This project focuses on developing a machine learning model to predict credit risk based on customer financial and demographic information.

Using the German Credit dataset, the objective is to classify customers into two risk categories: **Good Credit Risk** and **Bad Credit Risk**.

Several classification algorithms were implemented and evaluated. After comparing their predictive performance, the **Extra Trees Classifier** achieved the highest accuracy and was selected as the final model.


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

## Exploratory Data Analysis (EDA)

The exploratory analysis included:

- Statistical summaries and descriptive statistics.
- Missing-value and duplicate detection.
- Distribution analysis of numerical variables.
- Boxplots to examine outliers and relationships with credit risk.
- Categorical variable distribution analysis.
- Correlation analysis between numerical variables.
- Comparison of credit amounts and loan durations across risk categories.

## Data Preprocessing

The preprocessing steps :

1. Removing the observations containing missing values.
2. Selected relevant features for model development.
3. Applying Label Encoding to categorical variables and the target variable.
4. Spliting the dataset into training and testing sets.

**Train-test split:**
- Training set: 80%
- Testing set: 20%
- Stratified sampling was used to preserve class proportions.
- Random state: 1.

## The statistical Model

the Four Classification models were used :

- Decision Tree Classifier
- Random Forest Classifier
- Extra Trees Classifier
- XGBoost Classifier

## Model Evaluation and Results

The models were evaluated using accuracy on the held-out test set.

| Model | Accuracy |
|---|---:|
| Decision Tree | 59.05% |
| Random Forest | 65.71% |
| Extra Trees | **66.67%** |
| XGBoost | 63.81% |

### the Best Model turned out to be : Extra Trees Classifier

The Extra Trees Classifier achieved the highest test accuracy of **66.67%**, outperforming the other evaluated models.

The selected hyperparameters were:

```python
ExtraTreesClassifier(
    n_estimators=100,
    max_depth=None,
    min_samples_split=2,
    min_samples_leaf=2,
    class_weight="balanced",
    random_state=1s
)
```


## Conclusion

The project demonstrates the application of classification models in order to predict wheter a profil is a good or bad credit risk it did go from exploratory data analysis and preprocessing to model optimization.

Among the four evaluated algorithms, the Extra Trees Classifier achieved the best predictive accuracy and was selected as the final best model.
