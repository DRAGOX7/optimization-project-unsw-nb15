# Optimization Algorithms Course Project

**Adaptation to Data Distribution Shifts and Emerging Classes Using Optimization Algorithms and XAI**

Dataset: UNSW-NB15 (network intrusion detection), multi-class classification of `attack_cat` (10 classes).
The final report is `report/Project_Report.pdf` (Word version: `report/Project_Report.docx`).

## Folder contents (Task 24)

| Folder / file | What it contains |
|---|---|
| `report/` | Final report (PDF and DOCX) and all its figures |
| `notebooks/` | The project code: 9 Jupyter notebooks, already run, with all outputs |
| `colab/` | Google Colab versions of the 9 notebooks, one all-in-one Colab notebook (`optimization_project_all_in_one.ipynb`), and `unsw_nb15_colab_data.zip` (the data it needs) |
| `data/processed/` | Our working dataset: 87,045 records sampled from UNSW-NB15 |
| `data/splits/` | Old period: train / validation / historical test (60/20/20) |
| `data/scenarios/` | The four shift scenarios: P(X) shift, P(Y) shift, concept drift (15/30/45% flipped labels), emerging class |
| `data/selected/` | The same files with only the 14 GA-selected features + label (Task 7) |
| `models/` | Preprocessors and the trained Random Forest models (baseline, GA, optimized, XAI retrained, XAI optimized) |
| `results/` | All result tables: GA, PSO, GD/SGD/Newton, GA/PSO/SA, SHAP, final tables, extra experiments |
| `xai_datasets/` | SHAP attribution tables: one row per record, one column per feature, original label (Tasks 16-17) |
| `NUSW-NB15_features.csv` | Official description of the dataset columns |

## Notebooks

| Notebook | Content | Tasks |
|---|---|---|
| `01_data_preparation` | Load, clean, deduplicate, sample, old/new periods | 1-3 |
| `02_split_and_scenarios` | Preprocessing, splits, the four scenarios | 4-5 |
| `03_ga_feature_selection` | Genetic Algorithm feature selection | 6-7 |
| `04_model_comparison_and_pso` | Classifier comparison, PSO tuning, scenario evaluation | 8-11 |
| `05_optimizer_comparison` | GD/SGD/Newton and GA/PSO/SA comparison | 12-13 |
| `06_shap_xai_dataset` | SHAP explanations and the XAI tables | 14-17 |
| `07_xai_retraining_and_results` | XAI retraining, PSO, new class, final tables | 18-23 |
| `08_concept_drift_shap` | Retraining on flipped labels and comparing SHAP | extra |
| `09_class_imbalance` | Class weights and resampling for the rare classes | extra |

## How to run

**Locally:** Python 3.11 with pandas, numpy, scikit-learn, xgboost, shap, scipy, matplotlib and joblib. Run the notebooks in order (01 to 09). Notebook 01 needs the 4 raw files `UNSW-NB15_1.csv` ... `UNSW-NB15_4.csv` in this folder; to skip it, use the prepared sample already in `data/processed/` and start from notebook 02.

**Google Colab:** open `colab/optimization_project_all_in_one.ipynb`, run the first cell and upload `colab/unsw_nb15_colab_data.zip`, then Runtime -> Run all (about 1.5-2 hours).

## Raw data (not included)

The 4 original UNSW-NB15 CSV files (about 560 MB) are not included because of their size. They are public and can be downloaded from the official UNSW-NB15 page (UNSW Canberra). Everything after the sampling step is included, so all results can be reproduced without them.

Citation: Moustafa, N. and Slay, J. *UNSW-NB15: a comprehensive data set for network intrusion detection systems.* MilCIS 2015.

## Not included in this repository

Some files are too large for GitHub and are left out (see `.gitignore`):
- The 4 raw files `UNSW-NB15_1.csv` ... `UNSW-NB15_4.csv`: download them from the UNSW-NB15 page of UNSW Canberra and put them in the main folder. They are only needed for notebook 01; the prepared sample in `data/processed/` is included.
- The trained Random Forest models (`models/rf_*.joblib`): running notebooks 03-07 creates them again. The preprocessors are included.
