# CS5710 – Machine Learning

## Home Assignment 2 – Programming (Q7 & Q8)

**Student Name:** Sushmitha Reddy
**Student Id:** 700779842
**Course:** CS5710 – Machine Learning
**Semester:** Spring 2026

---

## 📌 Overview

This assignment implements:

* **Q7:** Decision Tree Classification on the Iris dataset
* **Q8:** k-Nearest Neighbors (kNN) classification with decision boundary visualization

All models were implemented using **scikit-learn** on the **Iris dataset**.

---

# 🔹 Q7 – Decision Tree (Iris Dataset)

### Implementation

* Used `DecisionTreeClassifier`
* Trained models with:

  * `max_depth = 1`
  * `max_depth = 2`
  * `max_depth = 3`
* Performed 70/30 train-test split with stratification
* Evaluated using training and test accuracy

### Observations

* **Depth = 1** → Low accuracy → Underfitting (high bias)
* **Depth = 2** → High and balanced accuracy → Good generalization
* **Depth = 3** → Very high training accuracy → Possible overfitting if test accuracy drops

This demonstrates the bias–variance tradeoff in decision trees.

---

# 🔹 Q8 – kNN Classification (2 Features)

### Implementation

* Used `KNeighborsClassifier`
* Features used:

  * Sepal Length
  * Sepal Width
* Tested values:

  * k = 1, 3, 5, 10
* Plotted decision boundaries using mesh grid

### Observations

* **k = 1** → Very complex boundaries → Overfitting (high variance)
* **k = 3** → Smoother boundaries → Better generalization
* **k = 5** → More stable regions
* **k = 10** → Very smooth boundaries → Possible underfitting (high bias)

This shows how increasing k reduces variance but increases bias.
