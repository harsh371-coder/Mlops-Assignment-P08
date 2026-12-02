# P08 — Docker Containerization

Package a delivery-time prediction service in a reproducible container.

**Academic coursework:** SCSE3040 Machine Learning Operations, Bennett University. This repository contains the practical notebook and student exercise work, based on the course lab materials.

## Concepts practiced

Dockerfile and image builds; container execution; API requests; logs and shutdown.

## Notebook

[Open the practical notebook](S24CSEU2011_P08.ipynb)

## Run locally

Use the existing course Python environment, or create a virtual environment and install Jupyter plus the relevant libraries:

```bash
python -m pip install jupyter numpy pandas scikit-learn joblib fastapi uvicorn
jupyter notebook
```

Open the notebook and execute the cells in order. Follow its environment checks and dataset setup; additional dependencies may be required. Docker Desktop must be running for container exercises. The repository also includes app.py, model.joblib, requirements.txt and Dockerfile.v2.

## Scope

This is a learning exercise, not a production deployment. Refer to notebook outputs and self-checks for results; execution has not been independently verified.

## Course source

[SCSE3040 lab materials](https://github.com/Bennett-MLOps-Lab/SCSE3040-Lab)
