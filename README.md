# Personalized Medication Recommendation System

Developer-focused overview of a small Flask application and ML workflow that predicts a likely disease from user-entered symptoms, then surfaces curated recommendations (description, precautions, medications, workouts, diets).

> Educational demo only. This is not a medical device and does not provide medical advice.

## Features

- Symptom input (text or voice) on a Bootstrap UI
- Symptom normalization and vectorization against a fixed vocabulary
- Inference with a trained Support Vector Classifier (SVC)
- Inline results: Disease, Description, Precautions, Medications, Workouts, Diets
- CSV-backed knowledge base living under `datasets/`

## Project layout

```
.
├─ main.py                      # Flask app and inference logic
├─ index.html                   # Home page (form + inline results)
├─ about.html                   # Project overview page
├─ models/
│  └─ svc.pkl                  # Trained SVC model artifact
├─ datasets/                    # Curated recommendation data
│  ├─ description.csv          # Disease → Description
│  ├─ diets.csv                # Disease → [Diet items]
│  ├─ medications.csv          # Disease → [Medications]
│  ├─ precautions_df.csv       # Disease → Precaution_1..4
│  ├─ symtoms_df.csv           # Symptom patterns used during exploration
│  └─ workout_df.csv           # Disease → Workout tips
├─ Training.csv                 # Training data used in the notebook
└─ Medicine Recommendation System.ipynb
```

## Tech stack

- Python, Flask
- scikit-learn (SVC for classification)
- NumPy, Pandas
- Bootstrap 5

## Getting started

Prerequisites: Python 3.10+ recommended.

1. Create a virtual environment (optional but recommended)

```powershell
# Windows PowerShell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

2. Install dependencies

```powershell
pip install flask numpy pandas scikit-learn
```

3. Run the app

```powershell
python main.py
```

Open http://127.0.0.1:5000 in your browser.

## Usage

- Enter symptoms separated by commas, e.g.: `itching, skin_rash, nausea`.
- After submission, results are shown inline on the same page.

Notes on symptom spelling:

- Internally, inputs are normalized to lowercase with underscores.
- A small alias map handles a few quirks (e.g., `foul_smell_of_urine` → `foul_smell_of urine`).
- Unknown or misspelled symptoms are ignored during prediction.

## Model and data

- The model artifact lives at `models/svc.pkl` (pickled scikit-learn SVC trained from `Training.csv`).
- Recommendation content comes from CSVs in `datasets/`.

Retraining the model:

1. Open `Medicine Recommendation System.ipynb`.
2. Run the training cells (SVC is used in the final section).
3. Save/replace `models/svc.pkl`.

Version compatibility:

- You may see a scikit-learn warning about unpickling a model trained with a different version.
- Two options:
  - Retrain in your current environment (recommended), or
  - Pin scikit-learn to the version used to create the artifact and re-create the environment.

## Troubleshooting

- ModuleNotFoundError: No module named 'flask'

  - Run `pip install flask` in your active environment.

- Model unpickle warning (scikit-learn InconsistentVersionWarning)

  - Safe for demos; to eliminate, retrain the model in your environment.

- CSV not found

  - `main.py` attempts both project root and `datasets/` fallback paths. Ensure the CSVs exist in one of those locations.

- Port already in use
  - Change the port in `app.run()` or stop the other process using port 5000.

## Security & privacy

- No persistence of user inputs is implemented in this demo.
- Review and harden before any real deployment (validation, logging, rate limiting, secrets, TLS, etc.).

## License / attribution

No license file is included. Add an appropriate license before distributing.

## Maintainers

- Primary app: `main.py`
- UI: `index.html`, `about.html`
- Data: `datasets/` CSVs

Contributions are welcome via PRs. Keep changes small, add a short description, and update the README if behavior changes.
