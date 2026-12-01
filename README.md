# Mushroom Edibility Classification

Binary classification pipeline comparing **Random Forest**, **Support Vector Classifier (SVC)**, and **K-Nearest Neighbors (KNN)** on the UCI Mushroom dataset (`70/30` stratified split, 5-fold cross-validation).

## Reproducing the Environment

1. Clone this repository:

       git clone https://github.com/atta-rahimi/mushroom-classification.git
       cd mushroom-classification

2. Create a virtual environment (Python 3.11+) and install dependencies:

       python -m venv .venv
       source .venv/bin/activate
       pip install -r requirements.txt

3. Open and run `notebooks/Mushroom_Classification.ipynb` from top to bottom.
