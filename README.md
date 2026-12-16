# 🌱 Crop Recommendation System — XGBoost + FastAPI

[![Live Demo](https://img.shields.io/badge/🤗%20Hugging%20Face-Live%20Demo-blue?style=for-the-badge)](https://huggingface.co/spaces/abdullah-ml/crop_recomndations1)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![XGBoost](https://img.shields.io/badge/XGBoost-189FDD?style=for-the-badge)](https://xgboost.readthedocs.io/)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)

A machine learning web application that recommends the optimal crop to cultivate based on soil nutrients (**N, P, K**) and environmental conditions (**temperature, humidity, pH, rainfall**) using an **XGBoost** classifier served via **FastAPI**.

🔗 **Live Demo:** [huggingface.co/spaces/abdullah-ml/crop_recomndations1](https://huggingface.co/spaces/abdullah-ml/crop_recomndations1)

---

## ✨ Features

- **7-Feature Agronomic Prediction:** Accepts Nitrogen (`N`), Phosphorus (`P`), Potassium (`K`), Temperature, Humidity, Soil pH, and Rainfall.
- **XGBoost + LabelEncoder Inference:** Fast predictions decoded back to human-readable crop names (`POST /predict`).
- **Dockerized Web UI:** Built with FastAPI, Jinja2 templates, and static assets on port `7860`.

---

## 📂 Project Structure

```text
Crop-_Recommendation-/
├── app.py               # FastAPI routes & XGBoost prediction logic
├── xgboost_model.pkl    # Trained XGBoost classifier
├── label_encoder.pkl    # Target crop label encoder
├── static/              # Stylesheets & static assets
├── templates/           # Jinja2 HTML UI
├── Dockerfile           # Container image (port 7860)
└── requirements.txt     # Dependencies
```

---

## 🚀 Getting Started

```bash
git clone https://github.com/abdallahatefhatem-boop/Crop-_Recommendation-.git
cd Crop-_Recommendation-
pip install -r requirements.txt
uvicorn app:app --host 0.0.0.0 --port 7860
```

### Docker

```bash
docker build -t crop-recommendation .
docker run -p 7860:7860 crop-recommendation
```
