# 07 · Artificial Intelligence and Machine Learning

AI concerns systems that perform tasks associated with intelligent behavior, including rule-based methods and learning-based approaches. Machine learning uses examples to fit models that can make useful predictions on new data. Deep learning is a family of ML methods using multi-layer neural networks.

## Math and statistics first
- Linear algebra: vectors, matrices, dot products and shapes.
- Probability: conditional probability, distributions, expectation.
- Statistics: mean, variance, median, outliers, sampling and uncertainty.
- Calculus: slopes and gradients; optimization adjusts model parameters to reduce a loss.

## Learning paradigms
Supervised learning uses labeled examples (regression predicts numbers; classification predicts classes). Unsupervised learning looks for structures without labels, e.g. clustering and dimensionality reduction. Reinforcement learning optimizes decisions from reward feedback; it is distinct from supervised classification.

## Model progression
Start with baseline models (mean or majority class). Learn linear and logistic regression, decision trees, random forests, gradient boosting, nearest neighbors, clustering and PCA. Compare methods using suitable metrics and reproducible splits, not prestige or complexity.

## Lab — train a classifier
```bash
python -m pip install scikit-learn
```
```python
from sklearn.datasets import load_iris
from sklearn.model_selection import train_test_split
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import classification_report, confusion_matrix

X, y = load_iris(return_X_y=True)
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.25, stratify=y, random_state=42
)
model = make_pipeline(StandardScaler(), LogisticRegression(max_iter=1000))
model.fit(X_train, y_train)
pred = model.predict(X_test)
print(confusion_matrix(y_test, pred))
print(classification_report(y_test, pred))
```
Expect a 3×3 confusion matrix and class metrics; do not assume an exact score. The pipeline learns preprocessing only from training data, avoiding look-ahead leakage. Model selection belongs in cross-validation on training data; keep the test set for final evaluation.

## Evaluation
True positive: positive correctly predicted; false positive: negative predicted positive; false negative: positive missed; true negative: negative correctly predicted.
- Accuracy = (TP+TN)/(TP+TN+FP+FN).
- Precision = TP/(TP+FP): how many predicted positives were correct.
- Recall = TP/(TP+FN): how many actual positives were found.
- F1 harmonically combines precision and recall; consider zero denominators and class averaging.
- Regression metrics include MAE and RMSE. For imbalanced data, use per-class metrics and assess PR curves.
- Avoid data leakage, train/test contamination, group or date split errors, and misleading single-metric reporting.

## Advanced
Learn feature engineering, regularization, calibration, hyperparameter search, fairness, explanations and model drift. Assess uncertainty, compare to baseline, and document where predictions should not be trusted.

## Exercises
Compare logistic regression with a decision tree, keeping the split unchanged. Deliberately overfit on a small dataset and investigate why test performance differs. Create your own small confusion matrix and compute precision and recall.

- [Scikit-learn user guide](https://scikit-learn.org/stable/user_guide.html)
- [Common pitfalls](https://scikit-learn.org/stable/common_pitfalls.html)
- [Model evaluation](https://scikit-learn.org/stable/modules/model_evaluation.html)
