# Part 3: Churn Prediction Model

## What this repo contains
- `churn_model.ipynb` — Full model training notebook (Leakage checks, XGBoost model, Evaluation).
- `model.pkl` — Trained XGBoost pipeline and feature names (Requires actual data to run and generate).
- `metrics.json` — Test set evaluation metrics.
- `model_card.md` — Ethical, performance, and business explanation of the model.
- `error_analysis.md` — Deep dive into false positives and false negatives.

## How to run

1. Clone the repo
2. Install dependencies: `pip install -r requirements.txt`
3. Ensure `../data/raw/` contains the necessary CSV files.
4. Run all cells in `churn_model.ipynb`. It will generate `model.pkl` and `metrics.json`.

## Dataset
Source: [Google Drive](https://drive.google.com/drive/folders/1PmLapJI1VSDgvl_AxARNKwM1MCd3WFX0)
"# churn-part3-model" 
