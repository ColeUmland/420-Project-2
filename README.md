# 420-Project-2

Project Description and Details: For this project, we competed in a Kaggle competition. The Kaggle competition  was an existing Kaggle competition from 9 years ago. Our challenge was to reduce the Root Mean Squared Log Error (RMSLE).

We were given a data set containing information about taxi rides from the greater New York City area. The variables gave us insight in pickup and drop-off locations within New York City as well as time , date, taxi company, and if the information was uploaded via the taxi or if it was held and uploaded later.

Goal: Practice the workflow of a Data Scientist from exploring data to building, evaluating, and communicating predictive models.

Models Used: Multivariate Logistic Regression, LASSO Regression, Random Regression Forest, XG Boost, and and Ensemble of all four models.

Training Method: Train & Test Splitting & K-Fold Cross Validation. We tried a train and test split before a k-fold cross validation technique to train our models.

Findings:

| Model | Logistic Regression | Random Forests | LASSO | XGBOOST | Ensemble Model |
|---|---|---|---|---|---|
| RMSLE via Cross Validation | .636 | .467 | .589 | .453 | .464 |

Via Test Set RMSLE, XGBOOST had the smallest RMSLE on the test set. Not only this, but the predictive score of XGBOOST was outside of the RMSLE standard deviation across training folds of the other models, meaning it had the greatest predictive ability of our five models.

## Dataset

Due to file size limitations, the full processed datasets
are hosted externally on Kaggle.

[Download the Processed NYC Taxi Dataset](https://www.kaggle.com/datasets/ethanleader/nyc-full)

The dataset includes three Parquet files:

- `train_processed.parquet` — Training data
- `test_processed.parquet` — Testing and model evaluation data
- `kaggle_test_processed.parquet` — Kaggle competition prediction data

These datasets contain engineered temporal, holiday,
rush-hour, and road-network features, including estimated
driving distances and travel times.

The original dataset is available through the
[NYC Taxi Trip Duration Competition](https://www.kaggle.com/competitions/nyc-taxi-trip-duration).
