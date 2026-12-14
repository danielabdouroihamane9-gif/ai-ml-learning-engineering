## 1. AI, machine learning, and deep learning

- **Artificial Intelligence (AI):** broad field of building systems that perform tasks associated with intelligent behavior.
- **Machine Learning (ML):** methods that learn patterns from data to make predictions or decisions.
- **Deep Learning (DL):** subset of ML using neural networks with multiple layers.

```text
Artificial Intelligence
└── Machine Learning
    └── Deep Learning
```

Linear regression and decision trees are machine-learning methods, but they are not deep learning.

### Main machine-learning paradigms


| Paradigm      | Training signal                  | Goal                                       | Example                |
| --------------- | ---------------------------------- | -------------------------------------------- | ------------------------ |
| Supervised    | Inputs paired with known targets | Predict target values/labels               | House-price prediction |
| Unsupervised  | Inputs without target labels     | Discover structure/patterns                | Customer clustering    |
| Reinforcement | Rewards from interaction         | Learn actions maximizing cumulative reward | Game-playing agent     |

## 2. What is supervised learning?

Supervised learning trains a model using examples for which both the input and the correct output are known. It learns a mapping:

$$
\hat{y} = f_\theta(x)

$$

- \(x\): input features (explanatory/independent variables).
- \(y\): true target (target/response/dependent variable).
- \(f_\theta\): model with learnable parameters \(\theta\).
- \(\hat{y}\): predicted target.

Example: a mushroom dataset might contain cap size, cap color, stalk width, and odor as features. The target is `poisonous` or `not_poisonous`.

### Essential terminology


| Term                 | Meaning                                        |
| ---------------------- | ------------------------------------------------ |
| Sample / observation | One example/row                                |
| Feature              | An input variable describing a sample          |
| Feature vector       | Feature values for one sample                  |
| Target / label       | Value the model must predict                   |
| Ground truth         | Actual correct target                          |
| Model                | Learned function mapping inputs to predictions |
| Parameter            | Value learned during training                  |
| Prediction           | Model output                                   |

For a house-price dataset:


| area_m2 | bedrooms | location |  price |
| --------: | ---------: | ---------- | -------: |
|      80 |        2 | A        | 120000 |
|     110 |        3 | B        | 185000 |
|      65 |        1 | A        |  95000 |

If predicting price, `area_m2`, `bedrooms`, and `location` are features \(X\); `price` is target \(y\). A column's role depends on the problem being solved.

## 3. Regression vs classification

### Regression

Predicts a **continuous numerical value**.

Examples: house price, temperature, sales, delivery time, energy consumption.

```text
Input:  house area = 100 m²
Output: predicted price = 180,000
```

### Classification

Predicts a **discrete class or label**.

Examples: spam/not spam, dog/cat, fraud/legitimate, churn/no churn.

A classifier may output probabilities, then use a threshold to assign a class:

```text
P(spam) = 0.91
P(not spam) = 0.09
```


| Question     | Regression          | Classification                           |
| -------------- | --------------------- | ------------------------------------------ |
| Prediction   | Continuous number   | Class/label                              |
| Example      | Price               | Fraud / not fraud                        |
| Typical loss | MSE                 | Cross-entropy                            |
| Metrics      | MAE, MSE, RMSE, R² | Accuracy, precision, recall, F1, ROC-AUC |

Choose the task based on the meaning of the target, not merely its storage type. Numeric values such as 0, 1, and 2 may be class identifiers rather than continuous quantities.

## 4. The objective: generalization

The goal is not to memorize training examples. It is to make accurate predictions on **new, unseen data**. This is called **generalization**.

- **Training:** compare predictions with known targets and adjust model parameters.
- **Inference:** use the trained model to predict for new inputs, whose targets may not be known yet.

A common objective is empirical risk minimization:

$$
\theta^* = \arg\min_\theta \frac{1}{n} \sum_{i=1}^{n} L(y_i, f_\theta(x_i))

$$

Here \(L\) is a loss function measuring prediction error, and \(n\) is the number of training examples.

A model with excellent training performance but poor unseen-data performance has failed to generalize.

## 5. Supervised-learning workflow

1. **Define the problem:** determine the target and what a useful prediction means.
2. **Collect data:** obtain relevant, representative observations and reliable labels.
3. **Explore (EDA):** inspect shape, types, distributions, missing values, outliers, duplicates, target balance, and relationships.
4. **Preprocess:** handle missing values, encode categorical variables, scale where needed, correct invalid data.
5. **Split:** create training and validation/test data appropriately.
6. **Train:** fit the algorithm on training data.
7. **Validate/select:** compare models and hyperparameters using validation or cross-validation.
8. **Test:** evaluate the final selected model on held-out test data.
9. **Deploy/monitor:** use it on new inputs and monitor performance/data changes.

In scikit-learn, `X` is usually shaped `(n_samples, n_features)` and `y` contains target values.

```python
X = df[["area_m2", "bedrooms"]]
y = df["price"]
```

### Train/test split

```python
from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(
    X, y,
    test_size=0.2,
    random_state=42
)
```

For classification, preserve class proportions when appropriate:

```python
X_train, X_test, y_train, y_test = train_test_split(
    X, y,
    test_size=0.2,
    random_state=42,
    stratify=y
)
```

Do not randomly shuffle time-series data if doing so would allow future observations to inform predictions about the past. Use chronological splits.

## 6. Algorithms introduced in the lecture

### 6.1 Linear regression

**Purpose:** regression.

Assumes the target can be approximated by a linear combination of features.

One feature:

$$
\hat{y} = wx + b

$$

Multiple features:

$$
\hat{y} = w_1 x_1 + \cdots + w_p x_p + b

$$

- \(w\): weights/coefficients.
- \(b\): bias/intercept.
- \(x\): input features.
- \(\hat y\): predicted numerical value.

The model learns weights and bias by minimizing a loss, commonly mean squared error:

$$
\text{MSE} = \frac{1}{n}\sum_{i=1}^{n}(y_i - \hat{y}_i)^2

$$

MSE squares errors, so large errors are penalized more strongly. It is sensitive to outliers and is expressed in squared target units.

```python
from sklearn.linear_model import LinearRegression
from sklearn.metrics import mean_absolute_error, mean_squared_error, r2_score

model = LinearRegression()
model.fit(X_train, y_train)
predictions = model.predict(X_test)

print("MAE:", mean_absolute_error(y_test, predictions))
print("MSE:", mean_squared_error(y_test, predictions))
print("R²:", r2_score(y_test, predictions))

print("Weights:", model.coef_)
print("Bias:", model.intercept_)
```

Limitations: a plain linear model may underfit nonlinear patterns. Coefficients are not automatically causal effects.

### 6.2 Logistic regression

**Purpose:** classification, despite its name.

It calculates a linear score:

$$
z = w^T x + b

$$

Then transforms it with the sigmoid function:

$$
\sigma(z) = \frac{1}{1 + e^{-z}}

$$

The output is between 0 and 1 and represents an estimated probability for the positive class. A threshold (often 0.5 by default) converts probability into a class. Choose the threshold based on the costs of errors.

Binary cross-entropy for one example:

$$
L = -\left[ y \log(p) + (1 - y)\log(1 - p) \right]

$$

Confident incorrect predictions receive a large penalty.

```python
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import accuracy_score, classification_report

model = LogisticRegression(max_iter=1000)
model.fit(X_train, y_train)

predictions = model.predict(X_test)
probabilities = model.predict_proba(X_test)

print("Accuracy:", accuracy_score(y_test, predictions))
print(classification_report(y_test, predictions))
```

- `predict()` returns class labels.
- `predict_proba()` returns estimated class probabilities.
- Scaling is often useful, especially when features have very different scales.

### 6.3 Decision trees

**Purpose:** regression and classification.

A decision tree repeatedly splits data using feature-based rules.

```text
                 area_m2 > 100?
                  /        \
                Yes         No
                /            \
        location = A?      Predict low
           /    \
         Yes     No
         /        \
   Predict high  Predict medium
```

- **Root:** first decision.
- **Internal node:** decision/split.
- **Branch/edge:** path after a decision.
- **Leaf:** final prediction.

For classification, splits seek purer class groups. One impurity measure is entropy:

$$
H(S) = -\sum_{k=1}^{K} p_k \log_2(p_k)

$$

Information gain:

$$
\text{IG} = H(\text{parent}) - \sum_j \frac{\vert{}S_j\vert{}}{\vert{}S\vert{}} H(S_j)

$$

A useful split reduces impurity. Gini impurity is another common classification criterion. Regression trees instead seek splits that reduce target variation/error.  

```python
from sklearn.tree import DecisionTreeClassifier
from sklearn.metrics import accuracy_score

model = DecisionTreeClassifier(max_depth=4, random_state=42)
model.fit(X_train, y_train)
predictions = model.predict(X_test)
print(accuracy_score(y_test, predictions))
```

Use `DecisionTreeRegressor` for regression. Trees capture nonlinear patterns and often do not require scaling, but deep trees can overfit and single trees can be unstable.

## 7. Overfitting, underfitting, and bias–variance

**Overfitting:** the model learns training-specific noise/details and performs poorly on unseen data.

Typical symptom: very good training score, much worse validation/test score.

**Underfitting:** the model is too simple or insufficiently trained to capture important patterns.

Typical symptom: poor training and validation scores.


| Situation    | Training error | Validation error |
| -------------- | ---------------- | ------------------ |
| Good fit     | Low            | Low              |
| Underfitting | High           | High             |
| Overfitting  | Very low       | Much higher      |

- **High bias:** assumptions are too restrictive; often underfitting.
- **High variance:** model is too sensitive to the training sample; often overfitting.

Ways to reduce overfitting:

- Regularization.
- Cross-validation for model selection.
- More representative training data.
- Early stopping for iterative algorithms.
- Reduce model complexity (e.g. limit tree depth).
- Remove leakage and irrelevant features.
- Use appropriate feature selection or valid data augmentation.

# 8. Regularization

Regularization discourages overly complex models by adding a penalty to the loss:

$$
\text{Objective} = \text{Data Loss} + \lambda \times \text{Penalty}

$$

\(\lambda\) controls penalty strength. Larger values generally mean stronger regularization; too much can cause underfitting.

### Ridge regression (L2)

$$
J(w) = \text{MSE}(w) + \lambda \sum_{j=1}^{p} w_j^2

$$

- Penalizes large coefficients.
- Shrinks coefficients toward zero.
- Usually does not set them exactly to zero.
- Can help with correlated features and coefficient instability.

```python
from sklearn.linear_model import Ridge

model = Ridge(alpha=1.0)
model.fit(X_train, y_train)
```

### Lasso regression (L1)

$$
J(w)=MSE(w)+\lambda\sum_{j=1}^{p}|w_j|

$$

- Shrinks coefficients.
- Can set some coefficients exactly to zero.
- Can perform a form of feature selection.

```python
from sklearn.linear_model import Lasso

model = Lasso(alpha=0.1)
model.fit(X_train, y_train)
```

**Slide correction:** the Lasso slide (page 20) has a wording error: it says L2 in one sentence, but Lasso uses **L1**. Ridge uses L2.

### Elastic Net

Combines L1 and L2 penalties:

```python
from sklearn.linear_model import ElasticNet

model = ElasticNet(alpha=0.1, l1_ratio=0.5)
model.fit(X_train, y_train)
```


| Property                   | Ridge (L2)           | Lasso (L1)               |
| ---------------------------- | ---------------------- | -------------------------- |
| Penalty                    | Squared coefficients | Absolute coefficients    |
| Shrinks coefficients       | Yes                  | Yes                      |
| Can make coefficients zero | Usually no           | Yes                      |
| Feature selection          | Not sparse by itself | Can produce sparse model |

Standardize features when scales differ and coefficient penalties should be comparable. Fit scaling on training folds only, ideally in a Pipeline.

## 9. Training, validation, and test sets

- **Training set:** fit model parameters.
- **Validation set:** compare models, tune hyperparameters, choose thresholds/configurations.
- **Test set:** final estimate of performance on held-out data.

Example split might be 70% training, 15% validation, 15% test, but there is no universally correct ratio.

The lecture's analogy:

- Training = problem sets.
- Validation = mock exam.
- Test = actual exam.

Do not repeatedly tune based on test results. That leaks information from the test set into model selection and makes the final estimate optimistic.

## 10. Cross-validation

A single validation split can produce a score strongly affected by the random split. Cross-validation repeats the process.

### K-fold

1. Divide training data into \(k\) folds.
2. Train on \(k-1\) folds.
3. Validate on the remaining fold.
4. Repeat until each fold has served as validation once.
5. Average the scores.

$$
CV\ Score=\frac{1}{k}\sum_{i=1}^{k}S_i

$$

For 4-fold:

```text
Run 1: [Val] [Train] [Train] [Train]
Run 2: [Train] [Val] [Train] [Train]
Run 3: [Train] [Train] [Val] [Train]
Run 4: [Train] [Train] [Train] [Val]
```

```python
from sklearn.model_selection import KFold, cross_val_score
from sklearn.linear_model import LinearRegression

cv = KFold(n_splits=5, shuffle=True, random_state=42)
scores = cross_val_score(
    LinearRegression(), X_train, y_train,
    cv=cv, scoring="neg_mean_squared_error"
)

mse_scores = -scores  # sklearn exposes loss metrics as negative scores
print(mse_scores)
print(mse_scores.mean())
```

Advantages: uses data efficiently and reduces dependence on one split. Cost: fits the model multiple times.

### Stratified K-fold

For classification, preserves approximate class proportions in each fold. Particularly useful with imbalanced classes.

```python
from sklearn.model_selection import StratifiedKFold, cross_val_score
from sklearn.linear_model import LogisticRegression

cv = StratifiedKFold(n_splits=5, shuffle=True, random_state=42)
scores = cross_val_score(
    LogisticRegression(max_iter=1000),
    X_train, y_train,
    cv=cv, scoring="f1"
)
print(scores.mean())
```

Other split strategies:

- `GroupKFold`: keep related groups (e.g. the same patient) together.
- `TimeSeriesSplit`: respect time order.
- Leave-One-Out: each sample is a validation fold; often expensive.

Choose splits that represent how genuinely new data will arrive.

## 11. Classification metrics

### Confusion matrix


|                 | Predicted positive | Predicted negative |
| ----------------- | -------------------: | -------------------: |
| Actual positive |                 TP |                 FN |
| Actual negative |                 FP |                 TN |

- TP: correctly predicted positive.
- TN: correctly predicted negative.
- FP: false alarm.
- FN: missed positive case.

$$
Accuracy=\frac{TP+TN}{TP+TN+FP+FN}

$$

$$
Precision=\frac{TP}{TP+FP}

$$

Of predicted positives, how many were correct?

$$
Recall=\frac{TP}{TP+FN}

$$

Of actual positives, how many were detected?

$$
F1=2\frac{Precision\cdot Recall}{Precision+Recall}

$$

$$
Specificity=\frac{TN}{TN+FP}

$$

- **Accuracy:** overall fraction correct.
- **Precision:** important when false positives are costly.
- **Recall/sensitivity:** important when missing positive cases is costly.
- **F1:** harmonic mean of precision and recall.
- **Specificity:** ability to correctly identify negatives.
- **ROC-AUC:** ranking discrimination across thresholds; it does not guarantee calibrated probabilities or an appropriate chosen threshold.

Accuracy can be misleading with imbalanced data. For fraud detection, medical screening, and similar tasks, inspect the confusion matrix, precision, recall, F1, and possibly PR-AUC/ROC-AUC.

```python
from sklearn.metrics import confusion_matrix, classification_report, roc_auc_score

print(confusion_matrix(y_test, predictions))
print(classification_report(y_test, predictions))

# Binary classification: probability of positive class
positive_probabilities = model.predict_proba(X_test)[:, 1]
print(roc_auc_score(y_test, positive_probabilities))
```

## 12. Regression metrics

$$
MAE=\frac{1}{n}\sum_{i=1}^{n}|y_i-\hat y_i|

$$

Average absolute error; same units as target.

$$
MSE=\frac{1}{n}\sum_{i=1}^{n}(y_i-\hat y_i)^2

$$

Squares errors; more sensitive to large errors.

$$
RMSE=\sqrt{MSE}

$$

Same units as target, but more sensitive to large errors than MAE.

$$
R^2=1-\frac{\sum_i(y_i-\hat y_i)^2}{\sum_i(y_i-\bar y)^2}

$$

R² compares the model against a mean-prediction baseline:

- 1: perfect.
- 0: equivalent to predicting the mean (under the standard definition).
- Below 0: worse than that baseline.

R² is not the percentage of predictions that are correct and does not imply causation.

```python
from sklearn.metrics import mean_absolute_error, mean_squared_error, r2_score
import numpy as np

print("MAE:", mean_absolute_error(y_test, predictions))
print("MSE:", mean_squared_error(y_test, predictions))
print("RMSE:", np.sqrt(mean_squared_error(y_test, predictions)))
print("R²:", r2_score(y_test, predictions))
```

## 13. Hyperparameters and tuning

- **Parameters:** learned from data (e.g. linear-model coefficients and intercept).
- **Hyperparameters:** settings selected outside the model's parameter-fitting process (e.g. tree depth, regularization strength, number of neighbors).


| Algorithm           | Example hyperparameters                              |
| --------------------- | ------------------------------------------------------ |
| Decision tree       | `max_depth`, `min_samples_split`, `min_samples_leaf` |
| Logistic regression | `C`, penalty, solver                                 |
| Ridge/Lasso         | `alpha`                                              |
| KNN                 | `n_neighbors`, distance metric                       |
| Random forest       | `n_estimators`, `max_depth`, `max_features`          |

### Grid search

Evaluates every combination in a predefined grid.

```python
param_grid = {
    "max_depth": [2, 4, 6, 8],
    "min_samples_split": [2, 5, 10]
}
```

This is \(4 \times 3=12\) combinations. With 5-fold CV, that is approximately 60 model fits, plus possible final refitting.

Pros: systematic and exhaustive within the supplied grid.
Cons: computationally expensive; cannot search outside the supplied values.

### GridSearchCV

```python
from sklearn.model_selection import GridSearchCV
from sklearn.tree import DecisionTreeClassifier

search = GridSearchCV(
    estimator=DecisionTreeClassifier(random_state=42),
    param_grid={
        "max_depth": [2, 4, 6, None],
        "min_samples_split": [2, 5, 10]
    },
    cv=5,
    scoring="f1",
    n_jobs=-1
)

search.fit(X_train, y_train)

print(search.best_params_)
print(search.best_score_)
best_model = search.best_estimator_
```

- `estimator`: model being tuned.
- `param_grid`: candidate values.
- `cv`: cross-validation configuration.
- `scoring`: metric for comparing candidates.
- `n_jobs=-1`: use available CPU cores where supported.
- `best_params_`: best configuration.
- `best_score_`: best mean CV score.
- `best_estimator_`: best fitted estimator.

The search is fitted on training data only. Keep the test set separate.

### Randomized search

Samples a fixed number of combinations rather than trying all combinations. Useful for broad spaces or limited compute.

```python
from sklearn.model_selection import RandomizedSearchCV
from scipy.stats import randint
from sklearn.tree import DecisionTreeClassifier

search = RandomizedSearchCV(
    DecisionTreeClassifier(random_state=42),
    param_distributions={
        "max_depth": randint(2, 20),
        "min_samples_split": randint(2, 20)
    },
    n_iter=30,
    cv=5,
    scoring="f1",
    random_state=42,
    n_jobs=-1
)
search.fit(X_train, y_train)
```

## 14. Data leakage — essential practical warning

**Data leakage** occurs when information that would not be available at prediction time improperly influences training or evaluation.

Examples:

- Scaling the entire dataset before splitting.
- Imputing missing values using the full dataset before splitting.
- Including a feature derived from the target or future information.
- Repeatedly changing the model based on test-set results.

Use a Pipeline so preprocessing is fitted only on training folds:

```python
from sklearn.pipeline import Pipeline
from sklearn.impute import SimpleImputer
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import LogisticRegression

pipeline = Pipeline([
    ("imputer", SimpleImputer(strategy="median")),
    ("scaler", StandardScaler()),
    ("model", LogisticRegression(max_iter=1000))
])

pipeline.fit(X_train, y_train)
predictions = pipeline.predict(X_test)
```

For mixed numerical/categorical columns, learn `ColumnTransformer` and `OneHotEncoder`. Put them in the pipeline so cross-validation fits each transformation inside each training fold.

## 15. End-to-end example

```python
from sklearn.datasets import load_breast_cancer
from sklearn.model_selection import train_test_split, StratifiedKFold, cross_val_score
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import classification_report, confusion_matrix

dataset = load_breast_cancer()
X, y = dataset.data, dataset.target

X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42, stratify=y
)

model = make_pipeline(
    StandardScaler(),
    LogisticRegression(max_iter=2000)
)

cv = StratifiedKFold(n_splits=5, shuffle=True, random_state=42)
scores = cross_val_score(model, X_train, y_train, cv=cv, scoring="f1")
print("Mean CV F1:", scores.mean())

model.fit(X_train, y_train)
test_predictions = model.predict(X_test)
print(confusion_matrix(y_test, test_predictions))
print(classification_report(y_test, test_predictions))
```

This sequence loads labelled data, holds out test data, evaluates the pipeline with CV on training data, fits on all training data, then evaluates once on the untouched test data.

## 16. Common mistakes

1. Confusing regression and classification; inspect target meaning.
2. Evaluating only training performance; it does not estimate generalization.
3. Tuning against test data; this contaminates final evaluation.
4. Ignoring class imbalance; accuracy can be misleading.
5. Choosing metrics without considering error costs.
6. Preprocessing before splitting; causes leakage.
7. Scaling every model automatically; trees usually do not require it, while many distance/gradient-based methods benefit from it.
8. Assuming regularization always helps; too much causes underfitting.
9. Assuming a complex model is automatically better.
10. Randomly splitting time-dependent observations.
11. Allowing the same person/customer/device into train and validation when grouped separation is required.
12. Treating predictive associations as causal effects.

## 17. Practical exercises

Use a tabular regression dataset (e.g. California Housing) and a classification dataset (e.g. Breast Cancer).

### Concept checks

1. Explain AI vs ML vs deep learning.
2. Compare supervised, unsupervised, and reinforcement learning.
3. Identify features and target in a house-price dataset.
4. Explain regression vs classification.
5. Define generalization.
6. Distinguish parameters and hyperparameters.
7. Explain training, validation, and test roles.

### Regression

1. Load data into pandas and inspect shape, types, missing values, and target distribution.
2. Separate `X` and `y`.
3. Split into train/test.
4. Train `LinearRegression`.
5. Calculate MAE, MSE, RMSE, and R².
6. Compare actual and predicted values.
7. Train Ridge and Lasso; compare metrics and coefficients.
8. Explain whether the model underfits or overfits.

### Classification

1. Inspect target class counts.
2. Split using `stratify=y`.
3. Train `LogisticRegression`.
4. Predict labels and probabilities.
5. Inspect confusion matrix, precision, recall, F1, and ROC-AUC where appropriate.
6. Train a `DecisionTreeClassifier`.
7. Compare training and validation performance.
8. Explain which error type is most costly for the application.

### Validation and tuning

1. Run 5-fold K-fold or Stratified K-fold.
2. Compare a linear model and a tree model.
3. Use `GridSearchCV` to tune tree depth.
4. Compare grid search with randomized search.
5. Evaluate the selected model on the test set only after selection is complete.
6. Explain how leakage could invalidate the evaluation.

## 18. Quick reference


| Concept / task      | Remember                                              |
| --------------------- | ------------------------------------------------------- |
| Supervised learning | Learn from inputs paired with known targets           |
| Features \(X\)      | Input variables                                       |
| Target \(y\)        | Value to predict                                      |
| Regression          | Predict continuous values                             |
| Classification      | Predict classes/labels                                |
| Generalization      | Performance on unseen data                            |
| Overfitting         | Fits training data too closely                        |
| Underfitting        | Fails to capture important patterns                   |
| Regularization      | Penalizes complexity/large parameters                 |
| K-fold CV           | Repeated train/validation splits                      |
| Hyperparameter      | Setting selected outside parameter fitting            |
| Data leakage        | Improper information contaminates training/evaluation |


| Task           | Algorithms                                            | Common metrics                           |
| ---------------- | ------------------------------------------------------- | ------------------------------------------ |
| Regression     | LinearRegression, Ridge, Lasso, DecisionTreeRegressor | MAE, MSE, RMSE, R²                      |
| Classification | LogisticRegression, DecisionTreeClassifier            | Accuracy, precision, recall, F1, ROC-AUC |

Useful scikit-learn methods:

- `fit(X, y)`: train.
- `predict(X)`: predict labels/values.
- `predict_proba(X)`: predict probabilities (supported models).
- `train_test_split()`: split.
- `cross_val_score()`: cross-validation.
- `GridSearchCV()`: exhaustive grid search.
- `RandomizedSearchCV()`: randomized search.
- `best_params_`, `best_score_`, `best_estimator_`: search results.

## 19. What to retain from this lecture

You should be able to:

- Explain \(X \rightarrow y\) and identify features/targets.
- Distinguish regression from classification.
- Explain generalization and why test data must remain unseen.
- Train and predict with linear regression, logistic regression, and decision trees.
- Recognize overfitting/underfitting from train vs validation performance.
- Explain Ridge (L2), Lasso (L1), and regularization strength.
- Explain K-fold and Stratified K-fold.
- Select basic regression/classification metrics.
- Distinguish parameters from hyperparameters.
- Run a basic `GridSearchCV`.
- Avoid leakage with correct splitting and Pipelines.

**Suggested order:** (1) features/targets and task types, (2) linear/logistic regression, (3) splitting and metrics, (4) overfitting and regularization, (5) cross-validation, (6) trees and hyperparameter tuning.

## 20. Source-slide coverage and clarifications

The 30-slide lecture covers:

- Slides 4–10: AI/ML/DL, ML intuition, learning paradigms, supervised learning, regression/classification, generalization, workflow.
- Slides 12–14: linear regression, logistic regression, decision trees.
- Slides 17–20: overfitting, regularization, Ridge, Lasso.
- Slides 22–25: training/validation/test, K-fold, Stratified K-fold.
- Slides 27–29: grid search and `GridSearchCV`.
- Slide 30: workflow summary.

Supplementary material added: underfitting, bias–variance intuition, classification and regression metrics, data leakage, Pipelines, randomized search, and additional validation strategies.
