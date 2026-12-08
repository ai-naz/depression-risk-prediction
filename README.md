# Predicting Depression Risk in U.S. Adults

Data Mining final project, KBTU.

## Team
| Member | Role |
|---|---|
| Azizbek Ainaz | Data selection and cleaning (`01_data_preparation.ipynb`), README |
| Oralova Arailym | EDA and feature engineering (`02_eda_features.ipynb`) |
| Kelis Karina | Modeling and evaluation (`03_modeling.ipynb`) |

## Problem
Depression is one of the most common mental health conditions, and many adults who
experience it are never identified. Using a national U.S. health survey, we study which
demographic, socioeconomic, health and substance-use factors are associated with a
major depressive episode, and build a classification model that identifies adults at risk.

- **Task:** binary classification
- **Target:** `depression_past_year`: major depressive episode in the past year (1 = yes, 0 = no)
- **Data after cleaning:** 45,133 adults; `clean.csv` has 30 columns (28 features, target, ID), `train.csv`/`test.csv` have 32 (+ 2 created features); 11.5% positive class
- **Coding notes:** `sexual_identity` code 6 ("I don't know what that question means") is treated as missing; `alcohol_onset` is ordered 1 = first drink under 15 … 4 = 21+, 5 = never drank

## Dataset
National Survey on Drug Use and Health (NSDUH) 2023, public-use file, SAMHSA.
- Downloaded from DataLumos: https://www.datalumos.org/datalumos/project/218342/version/V3/view
- File: `NSDUH/2023/NSDUH-2023-DS0001-bndl-data-stata_v1/NSDUH_2023.dta`
- Original size: 56,705 rows × 2,636 columns

The raw file because of its size (408 MB) is not in this repository. `clean.csv` is included, so notebooks 02 and 03 run without it.

## Setup
Requirements: Python 3.10+ with `pandas`, `numpy`, `matplotlib`, `seaborn`, `scipy`, `scikit-learn` (all included in Anaconda).

```bash
git clone https://github.com/ai-naz/depression-risk-prediction.git
cd depression-risk-prediction
```

Only needed to rerun notebook 01: download `NSDUH_2023.dta`, convert it to CSV and put it in the project folder:

```python
import pandas as pd
pd.read_stata("NSDUH_2023.dta", convert_categoricals=False).to_csv("NSDUH_2023.csv", index=False)
```

## File structure
```
├── 01_data_preparation.ipynb   column selection, cleaning, 2 new features, train/test split → clean.csv, data_dictionary.csv, train.csv, test.csv
├── 02_eda_features.ipynb       EDA, statistical tests, feature selection, PCA → selected_features.csv
├── 03_modeling.ipynb           baseline, models, tuning, evaluation
├── clean.csv                   cleaned dataset
├── data_dictionary.csv         column names, original NSDUH names, types, % missing
├── train.csv / test.csv        stratified 80/20 split (random_state = 42)
├── selected_features.csv       27 features kept by notebook 02
├── README.md
└── .gitignore                  excludes the raw NSDUH file
```

## Run order
All notebooks read and write files in the project folder.
1. `01_data_preparation.ipynb` (needs `NSDUH_2023.csv`; skip it if you use the provided `clean.csv`)
2. `02_eda_features.ipynb`
3. `03_modeling.ipynb`
