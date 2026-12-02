# Prediction of silver nanoparticle (AgNP) size from microfluidic synthesis conditions

Final project, *Machine Learning Models / Neural Networks*, MyDCI, FIAD-UABC (cycle 2026-2).
Author: Luis Antonio Ayala Hernández. Thesis director: Dr. Ulises Jesús Tamayo Pérez. Co-director: Dr. Francisco Casillas Figueroa.

## What this project does
It compares six regression models (mean baseline, Ridge, Decision Tree, Random Forest, XGBoost and an MLP neural network) that predict AgNP size (DLS, nm) from five synthesis descriptors of a public microfluidic dataset. Replicates of the same synthesis condition are never split between training and test (grouped hold-out + nested grouped 5-fold cross-validation).

## Data
`data/nathanael2023_SI_tableS1_long.csv`: Table S1 of the Supporting Information of Nathanael et al., *Chem. Eng. Res. Des.* 193 (2023) 65–74, doi:10.1016/j.cherd.2023.03.007 (CC BY 4.0). 53 conditions × 3 replicates = 159 rows. See `data/README_DATA.md`.

## How to run
**Google Colab (recommended, no installation):**
1. Open `notebooks/FP2026-2_Ayala_AgNP_size_pipeline.ipynb` in Colab (File › Upload notebook).
2. Runtime › Run all. When asked, upload `data/nathanael2023_SI_tableS1_long.csv`.
3. Runtime ≈ 15–25 min on the free CPU. Outputs are written to `results/` and zipped as `results_FP2026-2.zip`.

**Local (Python 3.13):**
```bash
pip install -r requirements.txt
jupyter notebook notebooks/FP2026-2_Ayala_AgNP_size_pipeline.ipynb
```
Put the CSV in `data/` before running; the upload cell is skipped if the file is already there.

## What each part of the notebook produces
| Cell | Output |
|---|---|
| 0 | Configuration (seed 42, grouped split, k = 5 outer / 4 inner) and hardware record |
| 1–2 | Data loading and integrity audit (`results/audit.json`) |
| 3 | Grouped hold-out split, 42/11 conditions (`results/test_condition_ids.csv`) |
| 4 | EDA on development data (`results/eda_*.csv`, `results/figures/eda_*.png`) |
| 5–6 | Nested grouped 5-fold CV (`results/kfold_per_fold.csv`, `results/table_kfold_mean_sd.csv`) |
| 7 | Final tuning, refit and single test evaluation (`results/table_holdout.csv`, `results/table_hyperparameters.csv`, `results/mlp_seeds_holdout.csv`) |
| 8 | Training and inference times (`results/table_times.csv`) |
| 9 | Figures (`results/figures/parity_*.png`, `kfold_rmse_boxplot.png`, `permutation_importance_rf.png`) |
| 10 | `requirements.txt`, `reproducibility_log.md` |
| 11–12 | Descriptive check of the chemical claims of the source paper; `pip freeze` |

## Main result (preliminary)
Grouped 5-fold CV: Random Forest RMSE 2.48 ± 0.30 nm, R² 0.73 ± 0.11; mean baseline RMSE 5.37 ± 1.08 nm. Median replicate SD (experimental noise): 0.80 nm.

## License
Code: MIT (see `LICENSE`). Data: CC BY 4.0, original authors (cite the article above).
