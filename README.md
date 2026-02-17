# Heart Disease Prediction API (FastAPI + scikit-learn + Docker)

A lightweight REST API that predicts the presence of heart disease using a trained scikit-learn pipeline saved in `model.joblib`.

## What’s inside
- **FastAPI** app exposing `POST /predict`
- Loads a trained model pipeline from **`model.joblib`**
- **Dockerized** deployment (Python 3.12 slim + Uvicorn)

---

## Project Structure
```txt
.
├── app.py               # FastAPI app (inference)
├── model.joblib         # Trained pipeline (scikit-learn)
├── requirements.txt     # Python deps
├── Dockerfile           # Container build/run
├── heart (1).csv        # Dataset (optional / for reference)
└── Untitled-1.ipynb     # Notebook (optional / experiments)
