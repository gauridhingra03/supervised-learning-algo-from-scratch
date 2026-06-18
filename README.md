# ML Algorithms from Scratch

Implementing core Machine Learning algorithms from scratch using only NumPy — no sklearn, no shortcuts.

---

## Algorithms Implemented

### 1. Linear Regression
- Gradient Descent optimization
- MSE (Mean Squared Error) loss
- Loss curve visualization

### 2. Logistic Regression
- Sigmoid activation
- BCE (Binary Cross-Entropy) loss
- Gradient Descent optimization
- Loss curve visualization

---

## Repository Structure

```
├── linear_regression.ipynb
├── logistic_regression.ipynb
└── README.md
```

---

## Requirements

```
numpy
matplotlib
```

Install via:
```bash
pip install numpy matplotlib
```

---

## Usage

```python
model = LinearRegression(learning_rate=0.01, n_iter=1000)
model.fit(X_train, y_train)
predictions = model.predict(X_test)
```

```python
model = LogisticRegression(learning_rate=0.1, n_iter=1000)
model.fit(X_train, y_train)
predictions = model.predict(X_test, threshold=0.5)
probabilities = model.get_probabilities(X_test)
```

---

*Built as part of learning ML fundamentals.*
