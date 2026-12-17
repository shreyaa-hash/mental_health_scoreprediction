# Mansik Santulan — Mental Health Score Prediction

<p align="center"><a href="https://mental-health-scoreprediction-1.onrender.com/"><strong>🌐 Live Demo</strong></a> &nbsp;•&nbsp; <a href="https://github.com/shreyaa-hash/mental_health_scoreprediction"><strong>💻 Source Code</strong></a></p>

A machine-learning project that estimates a mental-health score from student lifestyle and social-media usage information. The repository includes a trained model, a FastAPI prediction endpoint, and a simple web interface.

> **Important:** This is an educational prediction project, not a medical or clinical assessment tool. Its output must not be used as a diagnosis or as a substitute for professional support.

## Features
- Collects structured student information such as daily platform usage, study time, sleep, physical activity, and stress level.
- Validates input fields using Pydantic.
- Loads a saved machine-learning model for inference.
- Exposes a prediction endpoint through FastAPI.
- Includes HTML, CSS, and JavaScript files for the user interface.

## Tech Stack
- Python
- Pandas
- Scikit-learn
- Joblib
- FastAPI and Pydantic
- HTML, CSS, JavaScript

## Live Demo
[Open the deployed application](https://mental-health-scoreprediction-1.onrender.com/).

## Run Locally
```bash
git clone https://github.com/shreyaa-hash/mental_health_scoreprediction.git
cd mental_health_scoreprediction
pip install -r requirements.txt
uvicorn main:app --reload
```

Open the API documentation at `http://127.0.0.1:8000/docs` when the server is running. The saved model file `Mental_Health_Model.pkl` must be present in the project directory.

## Repository Contents
- `main.py` — FastAPI application and prediction endpoint.
- `Mental_Health_Model.pkl` — serialized trained model.
- `ML_Project.ipynb` — model exploration notebook.
- `index.html`, `style.css`, `script.js` — front-end files.
- `requirements.txt` — Python dependencies.

---
Developed by **Shreya Gupta** · [GitHub](https://github.com/shreyaa-hash)
