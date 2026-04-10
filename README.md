# 🐳 Cloud-Native-ML-Pipeline: Containerized Inference API

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit_Learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

> *A production-ready, end-to-end ML pipeline covering data ingestion, feature engineering, model benchmarking, and REST API deployment—fully containerized for reproducible, cloud-agnostic deployment.*

---

## 🎯 Architectural Context (Targeting EADP)
I engineered this project to master **MLOps and Cloud-Native Backend Services**. While many data science projects end in a Jupyter Notebook, enterprise systems require models to be deployed as scalable, highly available microservices. This repository demonstrates how to take a benchmark classification model, serialize it, wrap it in an asynchronous REST API, and containerize it for deployment on platforms like GCP or AWS.

---

## 🏗️ Pipeline Architecture

**1. Data Processing & Model Training**
* **Benchmarking:** Evaluates Logistic Regression, SVM, Random Forest, and KNN using 5-fold cross-validation.
* **Serialization:** The winning model (highest F1-score) and its preprocessing pipeline (StandardScaler) are serialized into `.pkl` artifacts using `joblib`.

**2. Asynchronous API Layer (FastAPI)**
* Exposes a high-performance `/predict` endpoint.
* Implements **Pydantic** for strict data validation, ensuring malformed inference requests return structured HTTP 422 errors rather than crashing the server.

**3. Containerization (Docker)**
* The entire inference engine is packaged into a lightweight, isolated Docker image, eliminating "works on my machine" friction and enabling seamless Kubernetes (K8s) orchestration.

---

## ⚙️ REST API Reference

**POST `/predict`**
Accepts a JSON payload of 30 structured numerical features and returns a deterministic classification.

*Example Request:*
```json
{
  "mean_radius": 17.99,
  "mean_texture": 10.38,
  "mean_perimeter": 122.80,
  "mean_area": 1001.0,
  "mean_smoothness": 0.1184
}
```

*Example Response:*
```json
{
  "prediction": "malignant",
  "confidence": 0.97,
  "model": "SVC",
  "status": "success"
}

```

---

## 📌 Relevance to AI Platform Engineering
This repository maps directly to modern enterprise AI infrastructure:
* **Cloud-Native Deployment:** Proves practical experience with Docker, essential for deploying AI services across distributed cloud environments.
* **Backend Services:** Demonstrates the ability to build robust, asynchronous APIs using FastAPI, separating ML logic from application routing.
* **End-to-End Ownership:** Showcases the complete lifecycle from data processing to a live, queryable endpoint.

---

## 🚀 Local Execution & Docker Instructions

### **Option 1: Native Execution**
```bash
# 1. Install dependencies
pip install -r requirements.txt

# 2. Execute training pipeline (generates .pkl artifacts)
python code/train.py

# 3. Launch FastAPI server
uvicorn main:app --reload

```

### **Option 2: Docker Containerization**
```bash
# 1. Build the isolated image
docker build . -t sklearn_fastapi_docker

# 2. Deploy the container on port 8000
docker run -p 8000:8000 sklearn_fastapi_docker

```

---
<p align="center"><i>Engineered by Sahil. Built for scalable ML deployment.</i></p>
