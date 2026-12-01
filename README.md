# Mushroom Edibility Classification

Binary classification pipeline comparing **Random Forest**, **Support Vector Classifier (SVC)**, and **K-Nearest Neighbors (KNN)** on the UCI Mushroom dataset using a `70/30` stratified train-test split and 5-fold cross-validation.

## Project Overview

* **Dataset:** UCI Mushroom Dataset (`edible = 0`, `poisonous = 1`)
* **Preprocessing:** Missing value (`?`) removal, constant column filtering (`veil-type`), and model-specific categorical encoding (`OrdinalEncoder` for tree-based models, `OneHotEncoder` for SVC and KNN)
* **Models Evaluated:** `RandomForestClassifier`, `SVC`, and `KNeighborsClassifier`

## Repository Structure

```text
├── data/                  # UCI Mushroom dataset
├── notebooks/             # Jupyter Notebook with full pipeline and visualizations
├── LICENSE                # CC0 1.0 Universal license
├── README.md              # Setup and reproduction guide
└── requirements.txt       # Python dependencies
```

## Reproducing the Environment

1. **Clone this repository:**

   ```bash
   git clone [https://github.com/atta-rahimi/mushroom-classification.git](https://github.com/atta-rahimi/mushroom-classification.git)
   cd mushroom-classification
   ```

2. **Create a virtual environment (Python 3.11+) and install dependencies:**

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate  # On Windows: .venv\Scripts\activate
   pip install -r requirements.txt
   ```

3. **Launch Jupyter and run `notebooks/Mushroom_Classification.ipynb` from top to bottom:**

   ```bash
   python -m notebook notebooks/Mushroom_Classification.ipynb
   ```
