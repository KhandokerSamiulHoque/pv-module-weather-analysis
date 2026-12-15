# Comparative Data Analysis of a PV Module System Considering Weather Parameters

My BSc thesis project at BRAC University (2021), done as a team. We logged two identical PV modules side by side for five months (November to March), one kept clean and one left to collect dust, along with module temperature, wind speed, humidity and air pressure. The thesis compared an artificial neural network, a random forest and linear regression for predicting module current from those readings. This repo holds the neural-network notebook and its results.

**Thesis:** *Comparative Data Analysis of a PV Module system considering weather parameters*, B.Sc. thesis, Department of EEE, BRAC University, June 2021. Authors: Nafiz Ahmed, Khandoker Samiul Hoque, Sabbir Ahmad, Didar Alam Siddiki. Supervisor: Dr. Md. Mosaddequr Rahman.

A 2026 reanalysis of the same data, with held-out days and month-level confidence intervals, is in [pv-current-estimation](https://github.com/KhandokerSamiulHoque/pv-current-estimation).

## Notebooks (2026 cleanup)

| Notebook | What it does | Open |
|---|---|---|
| `notebooks/pvweather_01_model_keras-ann-clean-vs-dusty.ipynb` | The thesis Keras network, one model per month and module, scored on each month's test day | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KhandokerSamiulHoque/pv-module-weather-analysis/blob/main/notebooks/pvweather_01_model_keras-ann-clean-vs-dusty.ipynb) |
| `notebooks/pvweather_02_figs_monthly-accuracy-rf-ann-mlr.ipynb` | Redraws the thesis charts of monthly accuracy for the three models | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KhandokerSamiulHoque/pv-module-weather-analysis/blob/main/notebooks/pvweather_02_figs_monthly-accuracy-rf-ann-mlr.ipynb) |

Both read the thesis data from `pv-current-estimation` (see [data/README.md](data/README.md)), so they run in Colab with no upload. To run them locally, install `requirements.txt`. Results are written to `results/notebook/`.

**ANN R² in % ("accuracy" in the thesis), thesis → 2026 run:**

| Month | Clean module | Dusty module |
|---|---|---|
| November | 96.24 → 95.36 | 94.79 → 93.40 |
| December | 73.38 → 72.28 | 78.42 → 66.81 |
| January | 75.11 → 85.46 | 70.66 → 74.04 |
| February | 82.14 → 91.37 | 89.83 → 84.74 |
| March | 90.57 → 89.89 | 87.85 → 90.79 |

Why the numbers moved:
- **One shared network.** The 2021 code set `sequential_model_dusty = sequential_model_clean`, so "clean" and "dusty" were the same network, trained in turn and carried from month to month. The 2026 notebook trains a fresh model for each month and module.
- **Rebuilt training sets.** The thesis trained each month on everything recorded up to its test day. Those cumulative files are rebuilt from the public monthly files. Checked against the original January and February files, row counts agree within 0.1% and about 97% of rows are identical.
- **One run per model.** That is not enough to say how much of each gap is noise.

## Contents (the 2021 files, kept as they are)
- `FINAL_Keras_Sequential(3)(1).ipynb`: data loading, Keras model training and evaluation
- `only_<Month>_train.csv`: monthly training data for December, January, February and March
- `ANN_<Month>_<clean|dusty>_<n>.png`: predicted vs. measured output for each month and module
- `accuracy.png`: model accuracy summary

## Run the 2021 notebook
The notebook was written for Google Colab. It mounts Google Drive and reads every CSV from `/content/gdrive/My Drive/ML/ALL/` (the `drive_path` and `folder_path` variables), and it saves the plots back to that folder. It needs `pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn` and `tensorflow`.

It does not run end to end as it is. One loading cell reads `<Month>_train.csv` and `<Month>_test.csv` for November to March, and a later one reads `only_<Month>_train.csv` and `only_<Month>_test.csv` for the same five months. Only the four `only_<Month>_train.csv` files for December to March are in this repo. The test files, the `<Month>_train.csv` files and `only_November_train.csv` are not.

The monthly training and held-out CSVs, with a reanalysis script that runs end to end, are in [pv-current-estimation](https://github.com/KhandokerSamiulHoque/pv-current-estimation).
