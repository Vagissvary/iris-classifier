# iris-classifier
Iris flower classification using k-NN and Decision Tree in Python (scikit-learn). VirtualWorks AI & ML Internship - Task 1.
# Iris Flower Classifier

This model predicts the species of an Iris flower (setosa, versicolor or virginica) from its sepal and petal measurements.

## How to run
1. Open the notebook in Google Colab (or Jupyter).
2. Runtime > Run all. No extra files are needed.

## Results (test set)
| Model | Accuracy |
|---|---|
| Baseline (most frequent) | 33.33% |
| k-nearest neighbours (k = 5) | 100% |
| Decision tree | 93.33% |

Confusion matrix of the chosen model:

![k-NN Confusion matrix](confusion_matrix.png)

## Conclusion
I chose the k-NN model because it gave the highest test accuracy of 100%. It performed much better than the baseline, which always predicts the same species. Setosa is easy to identify because its petals are much smaller. Versicolor and virginica are harder to separate because their measurements overlap.
