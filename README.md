# Breast Cancer Diagnosis Prediction

A small Streamlit demonstration that takes ten numeric measurements, scales
them with a saved scaler, and uses a saved classification model to display a
benign or malignant prediction.

## Run locally

Python 3 is required. From the repository directory:

```bash
python -m venv .venv
```

Activate the environment and install dependencies:

```powershell
# Windows PowerShell
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

Start the app:

```powershell
streamlit run "app (1).py"
```

Open the local URL printed by Streamlit (usually `http://localhost:8501`).

## Inputs

The interface requests these measurements: `Perimeter Worst`, `Area Worst`,
`Radius Worst`, `Concave Points Worst`, `Concave Points Mean`, `Perimeter
Mean`, `Area Mean`, `Radius Mean`, `Area SE`, and `Concavity Mean`.

The prediction code expects `model.pkl` and `scaler.pkl` in the repository
folder. It applies the scaler before calling the classifier.

## Important medical disclaimer

This repository is an educational software demonstration, not a medical
device. Its output is not a diagnosis and must not be used to make healthcare
decisions. A qualified healthcare professional should assess any medical
concerns. The repository does not include model-training code or a documented
clinical validation process.

Only load model and scaler files from sources you trust: Python pickle/joblib
artifacts can execute code when loaded.
