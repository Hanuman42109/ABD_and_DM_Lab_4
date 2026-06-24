# Lab 4: Regression Analysis with Regularization Techniques

## Purpose
This lab implements and compares five regression techniques on the **sklearn Diabetes dataset**:

| Step | Model |
|------|-------|
| 2 | Simple Linear Regression (BMI feature only) |
| 3 | Multiple Linear Regression (all 10 features) |
| 4 | Polynomial Regression (degrees 2, 4, 8) |
| 5 | Ridge Regression (L2 regularization) |
| 5 | Lasso Regression (L1 regularization) |

Models are evaluated with **MAE, MSE, RMSE, and R²**.

## Auto-generated Screenshots
**Every table and chart is automatically saved to the `screenshots/` folder** when you click *Run All* in Jupyter.  
19 PNG files are produced, numbered sequentially (e.g. `01_step1_missing_values.png`).

## Key Insights
1. **Multiple Regression** outperforms Simple Linear Regression significantly (R² ~0.53 vs ~0.33) because disease progression is inherently multivariate.
2. **Polynomial Regression** shows clear overfitting at degree 8 - training R² keeps rising while test R² drops below degree 2.
3. **Ridge and Lasso** both match Multiple Regression performance; on this dataset regularization provides stability rather than a dramatic accuracy boost.
4. **Lasso** performs automatic feature selection - at alpha=10 it zeros out several features entirely.
5. **Alpha tuning** is critical: very small alpha ≈ no regularization; very large alpha ≈ underfitting.

## Challenges & Decisions
- **Feature choice for SLR/Polynomial:** Selected `bmi` as it has the highest Pearson correlation with the target.
- **StandardScaler inside Pipeline:** Essential for Polynomial Regression to avoid numerical instability from large exponentiated values.
- **`matplotlib.use("Agg")`:** Set at import time so all plots render correctly in headless/notebook environments and save reliably to disk.
- **Table screenshots:** Used `matplotlib` table rendering to save all metric DataFrames as PNG images alongside the charts.

## How to Run

1.**Clone the repository**

```bash
   git clone https://github.com/Hanuman42109/ABD_and_DM_Lab_4
   cd ABD_and_DM_Lab_4
```

2.**Create and activate a virtual environment**

```bash
   python -m venv venv
   venv\Scripts\activate        # Windows
   source venv/bin/activate     # Mac/Linux
```

3.**Install dependencies**

```bash
   pip install pandas numpy matplotlib seaborn scikit-learn ipykernel notebook
```

4.**Open in VS Code**

- Open the project folder in VS Code
- Press `Ctrl+Shift+P` → **Python: Select Interpreter** → choose `venv`
- Open `ABD_and_DM_Lab_4.ipynb`
- Click **Run All**
