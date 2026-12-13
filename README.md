# Machine Learning

A personal learning repository containing study notes, hands-on Jupyter Notebook projects, datasets, and reference materials covering Exploratory Data Analysis (EDA), feature preprocessing, and supervised machine learning.

## Repository Structure

```text
Machine-Learning-/
├── My-material/
│   ├── Notes/
│   │   ├── Day 1 notes.pdf
│   │   ├── Day 2 Notes.pdf
│   │   ├── Day 5 Notes.pdf
│   │   └── Video 3/
│   └── Projects/
│       ├── Day 3 - Project 1/
│       │   ├── insurance.csv
│       │   └── project1.ipynb
│       ├── Day 4 - Project 2/
│       │   ├── heart.csv
│       │   └── project2.ipynb
│       └── Day 5/
│           ├── Day 5 - Project 1/
│           │   ├── insurance.ipynb
│           │   └── project1.ipynb
│           └── Day 5 - Project 2/
│               ├── for-car-price-prediction.ipynb
│               └── ford.csv
└── Reference-Material/
    ├── Machine-Learning-Part-1/
    │   ├── Heart.ipynb
    │   ├── heart.csv
    │   ├── insurance.csv
    │   └── insurance.ipynb
    ├── Machine-Learning-Part-2/
    ├── Machine-Learning-Part-3/
    └── Machine-Learning-Part-4/
```

## Contents

### Notes (`My-material/Notes/`)
- **Day 1 notes.pdf** — Day 1 study notes
- **Day 2 Notes.pdf** — Day 2 study notes
- **Day 5 Notes.pdf** — Day 5 study notes

### Projects (`My-material/Projects/`)
- **Day 3 - Project 1 (Insurance EDA & Preprocessing):** Exploratory Data Analysis on `insurance.csv` with `pandas`, `seaborn`, and `matplotlib`, statistical feature testing (`pearsonr`, `chi2_contingency`), and feature scaling (`StandardScaler`).
- **Day 4 - Project 2 (Heart Disease EDA & Preprocessing):** Exploratory Data Analysis and scaling on `heart.csv`.
- **Day 5 - Project 1 (Insurance Cost Regression):** Extends the insurance analysis with `LinearRegression`, `train_test_split`, and evaluation via `mean_squared_error` and `r2_score`.
- **Day 5 - Project 2 (Ford Car Price Prediction):** Exploratory Data Analysis and `LinearRegression` modeling on `ford.csv`, evaluated with `r2_score`, `mean_absolute_error`, and `mean_squared_error`.

### Reference Material (`Reference-Material/`)
- **Machine-Learning-Part-1:** Reference notebooks (`Heart.ipynb`, `insurance.ipynb`) and corresponding CSV datasets (`heart.csv`, `insurance.csv`).
- **Machine-Learning-Part-2 / 3 / 4:** Directories reserved for upcoming reference modules.

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/ronitmexson2924/Machine-Learning-.git
   cd Machine-Learning-
   ```

2. Create and activate a virtual environment (optional):
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

3. Install common dependencies used across the notebooks:
   ```bash
   pip install numpy pandas matplotlib seaborn scipy scikit-learn jupyter kagglehub
   ```

4. Launch Jupyter Notebook:
   ```bash
   jupyter notebook
   ```
