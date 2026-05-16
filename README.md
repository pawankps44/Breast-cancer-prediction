# Breast Cancer Treatment Response Prediction

## Overview

This project applies machine learning to predict breast cancer treatment outcomes using clinical variables and MRI-derived radiomics features collected before chemotherapy.

The project contains two tasks:

- **Pathological Complete Response (PCR)**: binary classification.
- **Relapse-Free Survival (RFS)**: regression.

## Author

**Pawan Subramanyan Krishnamoorthy**

## Repository Structure

```text
.
├── data/
│   ├── TrainDataset2025.csv
│   └── FinalTestDataset2025.xls
├── models/
│   ├── catboost_fs_final.pkl
│   ├── num_imputer.joblib
│   ├── selected_features.pkl
│   ├── svr_final_trained_on_all.joblib
│   ├── to_drop.json
│   └── meta.json
├── outputs/
│   ├── PCRPredictions.csv
│   └── RFSPrediction.csv
├── FinalTrainPCR.ipynb
├── FinalTestPCR.ipynb
├── FinalTrainRFS.ipynb
├── FinalTestRFS.ipynb
├── requirements.txt
├── .gitignore
└── README.md
```

`models/` and `outputs/` are created when the notebooks are run. If you choose to commit generated artifacts, the current `.gitignore` allows them to be pushed.

## Dataset Files

The notebooks expect the dataset files at these relative paths:

```text
data/TrainDataset2025.csv
data/FinalTestDataset2025.xls
```

The notebooks do not use Google Drive, Azure, or machine-specific absolute paths. Missing values encoded as `999` are replaced with `NaN` during preprocessing.

## Notebook Workflow

Run the notebooks in this order:

1. `FinalTrainPCR.ipynb`
   - Reads `data/TrainDataset2025.csv`
   - Trains the PCR classification pipeline
   - Saves the PCR model bundle to `models/catboost_fs_final.pkl`

2. `FinalTestPCR.ipynb`
   - Reads `data/FinalTestDataset2025.xls`
   - Loads `models/catboost_fs_final.pkl`
   - Saves predictions to `outputs/PCRPredictions.csv`

3. `FinalTrainRFS.ipynb`
   - Reads `data/TrainDataset2025.csv`
   - Trains the RFS regression pipeline
   - Saves model artifacts to `models/`

4. `FinalTestRFS.ipynb`
   - Reads `data/FinalTestDataset2025.xls`
   - Loads the saved RFS artifacts from `models/`
   - Saves predictions to `outputs/RFSPrediction.csv`

## Installation

Create and activate a virtual environment.

Windows CMD / PowerShell:

```cmd
python -m venv .venv
.venv\Scripts\activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

macOS / Linux:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

For VS Code or Jupyter notebooks, register the virtual environment as a kernel:

```cmd
python -m ipykernel install --user --name breast-cancer-venv --display-name "Python (.venv breast cancer)"
```

Then select **Python (.venv breast cancer)** as the notebook kernel.

## Running from Command Line

You can also execute the notebooks from the terminal after activating `.venv`:

```cmd
jupyter nbconvert --to notebook --execute --inplace FinalTrainPCR.ipynb
jupyter nbconvert --to notebook --execute --inplace FinalTestPCR.ipynb
jupyter nbconvert --to notebook --execute --inplace FinalTrainRFS.ipynb
jupyter nbconvert --to notebook --execute --inplace FinalTestRFS.ipynb
```

## Outputs

Prediction files are saved to:

```text
outputs/PCRPredictions.csv
outputs/RFSPrediction.csv
```

## Main Technologies

- Python
- Pandas, NumPy, SciPy
- Scikit-learn
- CatBoost
- LightGBM
- Optuna
- UMAP
- Category Encoders
- Matplotlib, Seaborn
- Joblib
