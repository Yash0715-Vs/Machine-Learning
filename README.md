# Machine Learning

A workspace for learning and practicing core machine learning concepts from scratch in Python.

## Contents

- [`ML_From_Scratch.ipynb`](ML_From_Scratch.ipynb) — An introductory Jupyter notebook centered on a hotel booking scenario (*"Can a hotel predict cancellations when a booking is made?"*).

### Topics Covered in `ML_From_Scratch.ipynb`

1. **Regression — Predicting a Number (`LinearRegression`)**
   - Estimates a guest's total spending from the number of nights stayed.
   - Introduces Mean Absolute Error (MAE) and extrapolation risks.
2. **Classification — Predicting Cancellations (`DecisionTreeClassifier`)**
   - Simulates booking data (`lead_time`, `requests`, `is_canceled`) and performs a stratified 80/20 train/test split (`train_test_split`).
   - Explores cancellation rates with Pandas and Matplotlib, trains a depth-2 decision tree, inspects predicted probabilities (`predict_proba`), and evaluates against a majority-class baseline using accuracy, precision, recall, and a confusion matrix.
3. **Clustering — Finding Groups Without a Target (`KMeans`)**
   - Scales guest features (`nights`, `daily_spend`) with `StandardScaler` and groups stays into two clusters using `KMeans`.
4. **Practice & Self-Check**
   - Five self-check questions (with answers) covering regression vs. classification vs. clustering, data leakage, precision/recall calculation, overfitting, and model drift.

## Prerequisites

- Python 3
- Libraries: `numpy`, `pandas`, `matplotlib`, `scikit-learn`

Install dependencies if needed:

```bash
pip install numpy pandas matplotlib scikit-learn
```

## Getting Started

1. Clone the repository:

   ```bash
   git clone https://github.com/Yash0715-Vs/Machine-Learning.git
   cd Machine-Learning
   ```

2. Open `ML_From_Scratch.ipynb` in VS Code (with the Python and Jupyter extensions) or Jupyter Notebook.
3. Select a Python kernel and run the cells in order.
