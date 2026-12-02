# Mushroom Edibility Classification

Binary classification and feature-ablation pipeline comparing **Random Forest**, **Support Vector Classifier (SVC)**, and **K-Nearest Neighbors (KNN)** on the UCI Mushroom dataset using a `70/30` stratified train-test split, a `52:48` balanced training set, and 5-fold stratified cross-validation.

## Project Overview

- **Dataset:** UCI Mushroom Dataset (`5,644` complete rows after cleaning; `edible = 0`, `poisonous = 1`)
- **Preprocessing & Balancing:**
  - Removed `2,480` rows with missing `?` values in `stalk-root` and dropped the zero-variance `veil-type` column (`21` predictive features remaining)
  - Applied a `70/30` stratified split (`3,950` train / `1,694` test) and downsampled the majority `edible` class in the training split only to a **52:48** ratio (`3,144` rows: `1,635` edible, `1,509` poisonous), leaving the `1,694`-sample test set untouched (`61.8%` edible / `38.2%` poisonous)
  - Built leak-free `scikit-learn` pipelines with `OrdinalEncoder` for Random Forest and `OneHotEncoder` for SVC and KNN
- **Models Evaluated:** `RandomForestClassifier`, `SVC`, and `KNeighborsClassifier` (tuned via 5-fold `GridSearchCV` optimizing for `Recall` to minimize false negatives)
- **Feature Ablation Study (Steps 8–13):** Evaluates real-world visual classification by dropping `14` sensory, spore, and underside anatomical features (`odor`, `spore-print-color`, `bruises`, `gill-*`, `stalk-shape`, `stalk-root`, `stalk-surface-*`, `ring-*`, `veil-color`) and retaining only `7` external macro/environmental traits (`habitat`, `stalk-color-above-ring`, `stalk-color-below-ring`, `cap-color`, `population`, `cap-surface`, `cap-shape`)

## Repository Structure

```text
├── data/                  # UCI Mushroom dataset
├── notebooks/             # Jupyter Notebook with full 13-step pipeline and visualizations
├── LICENSE                # CC0 1.0 Universal license
├── README.md              # Setup, methodology, and results summary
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

3. **Launch Jupyter from the repository root and run `notebooks/Mushroom_Classification.ipynb` from top to bottom:**

   ```bash
   jupyter notebook notebooks/Mushroom_Classification.ipynb
   ```

## Results Summary

### 1. Full Feature Set (`21` Features vs. Top `5` Features)

| Model | Encoding | Test Accuracy (21 / Top 5) | Test Recall (21 / Top 5) | Test ROC-AUC (21) |
| :--- | :--- | :---: | :---: | :---: |
| **Random Forest** | `OrdinalEncoder` | 100.0% / 99.82% | 100.0% / 99.54% | 1.0000 |
| **SVC (`linear`, `C=0.1`)** | `OneHotEncoder` | 100.0% / 99.65% | 100.0% / 99.07% | 1.0000 |
| **K-Nearest Neighbors (`k=3`)** | `OneHotEncoder` | 100.0% / 99.82% | 100.0% / 99.54% | 1.0000 |

### 2. Macro & Environmental Ablation Set (`7` Features vs. Top `4` Features)

| Model | Tuned Hyperparameters | Test Accuracy (7 / Top 4) | Test Recall (7 / Top 4) | Test ROC-AUC (7) | False Negatives (of 647) |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **Random Forest** | Default / Tuned Ensemble | 95.87% / 91.09% | 93.35% / 86.24% | 0.9956 | 43 |
| **SVC** | `kernel='rbf'`, `C=10.0` | 95.99% / 91.09% | 93.35% / 86.24% | 0.9865 | 43 |
| **K-Nearest Neighbors** | `n_neighbors=3`, `weights='distance'` | 94.92% / 91.09% | 92.27% / 80.83% | 0.9776 | 50 |

### Key Takeaways

- **Deterministic Markers Drive 100% Accuracy:** With all `21` features, `odor` (`0.290` Gini importance) and `spore-print-color` (`0.190`) uniquely separate edible and poisonous species across all `1,694` test samples.
- **Ambiguity Under External-Only Traits:** Removing the `14` diagnostic and underside traits introduces genuine species overlap; predictive importance shifts to `habitat` (`0.2133`), `stalk-color-above-ring` (`0.1935`), `stalk-color-below-ring` (`0.1924`), `cap-color` (`0.1631`), and `population` (`0.1555`).
- **Model Trade-offs & Safety Implications:** A non-linear `rbf` kernel (`C=10.0`) enables SVC to reach the highest point accuracy (`95.99%`), while Random Forest maintains the strongest probability discrimination (`0.9956` ROC-AUC). However, `43` to `50` poisonous test mushrooms are still misclassified as edible without diagnostic traits, confirming that visual macro features alone are insufficient for safe toxicity screening.
