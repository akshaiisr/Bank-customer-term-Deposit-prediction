# Predicting Customer Term-Deposit Subscription Using Machine Learning

This project predicts whether a bank customer will subscribe to a term deposit using machine learning models. The project compares multiple classification algorithms and evaluates their performance on the UCI Bank Marketing dataset.

## Dataset
- **Dataset:** UCI Bank Marketing Dataset (`bank-additional-full.csv`)
- **Source:** UCI Machine Learning Repository
- **Records:** 41,188 (41,176 after removing duplicates)
Dataset Link: (https://archive.ics.uci.edu/dataset/222/bank+marketing)

## Project objective
- Analyze the Bank Marketing dataset.
- Build machine learning models to predict term deposit subscriptions.
- Compare multiple classification algorithms.
- Evaluate model performance using various metrics.
- Provide insights for improving marketing strategies.

  ## Approach
The project followed a complete machine learning workflow:

1. Data collection and audit
2. Data cleaning and duplicate removal
3. Data preprocessing
   - Missing value handling
   - Feature scaling
   - One-hot encoding
   - Leakage prevention (excluding call duration)
4. Chronological train-validation-test split
5. Model training
6. Model evaluation
7. Feature importance analysis
8. Business interpretation of results

## Key Findings
- Random Forest achieved the best overall validation performance among the tested models.
- The dataset was highly imbalanced, making accuracy alone an unreliable evaluation metric.
- Average Precision and ROC-AUC indicated that the predictive performance remained close to the baseline.
- Lowering the classification threshold significantly increased recall but also produced many false positives.
- Feature importance analysis showed that variables such as **month**, **consumer confidence index**, **education**, and **previous campaign outcome** had the greatest influence on predictions.
- The model demonstrated limited practical value for real-world marketing campaigns, highlighting the need for additional data and further model improvement.

  ## Results
- Best performing model: **Random Forest**
- Compared four classification models.
- Evaluated using validation and independent test datasets.
- Generated confusion matrix and feature importance analysis.
- Produced business insights for customer targeting.


## Demo Video




