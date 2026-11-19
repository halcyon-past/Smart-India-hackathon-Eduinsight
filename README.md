# EduInsight 🎓📊

<div align="center">

### Predictive Educational Analytics & Early Student Dropout Detection System
*Developed for Smart India Hackathon (SIH) 2023*

[![React 18](https://img.shields.io/badge/React-18.2-61DAFB.svg?style=flat&logo=react&logoColor=black)](https://react.dev/)
[![Flask](https://img.shields.io/badge/Flask-2.x-000000.svg?style=flat&logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Machine_Learning-F7931E.svg?style=flat&logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.3-38B2AC.svg?style=flat&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)

</div>

---

## 📌 Overview

**EduInsight** is an end-to-end predictive analytics platform designed to tackle student attrition in educational institutions. Developed as a solution for the **Smart India Hackathon (SIH) 2023**, the system leverages machine learning trained on demographic, socio-economic, and academic indicators to flag at-risk students before dropout events occur—enabling timely counseling and institutional interventions.

The project pairs a **Scikit-Learn ML pipeline** (handling class imbalance via SMOTE and serialized via Joblib) with a lightweight **Flask REST API** backend and an interactive **React + Tailwind + GSAP** analytics dashboard.

---

## 🏗️ Architecture

```mermaid
flowchart LR
    subgraph Data & ML Pipeline ["🧠 ML Pipeline"]
        Dataset[(Student Dataset)] --> Preprocess[Interpolation & Label Encoding]
        Preprocess --> SMOTE[SMOTE Imbalance Balancing]
        SMOTE --> Train[Classifier Training & Evaluation]
        Train --> Model[Exported model.pkl]
    end

    subgraph Backend ["⚡ Flask API"]
        Model --> FlaskApp[Flask REST Service]
        FlaskApp --> PredictEndpoint["POST /predict"]
    end

    subgraph Frontend ["💻 React Client"]
        User([Educator / Admin]) --> Dashboard[React + Tailwind UI]
        Dashboard --> Form[Student Attribute Input]
        Form --> Axios[Axios HTTP Client]
        Axios --> PredictEndpoint
    end
```

---

## ✨ Key Features

- **Predictive Risk Modeling:** Predicts whether a student is likely to continue or drop out based on multi-factor features (socio-economic status, household factors, attendance, and demographics).
- **Class-Imbalance Handling:** Utilizes **SMOTE** (Synthetic Minority Over-sampling Technique) to ensure robust detection of minority dropout cases without bias.
- **Microservice REST API:** Modular Flask service exposing high-throughput prediction endpoints for easy integration with existing school SIS/ERP databases.
- **Interactive UI Dashboard:** Built with **Vite + React 18**, styled with **Tailwind CSS**, and animated with **GSAP** for responsive school administration monitoring.
- **Explainable Metrics:** Input forms allowing academic counselors to simulate risk factors and identify key triggers behind student vulnerability.

---

## 🛠️ Tech Stack

- **Machine Learning & Data Science:** Python, Scikit-Learn, Pandas, NumPy, Imbalanced-Learn (SMOTE), Seaborn, Matplotlib, Joblib
- **Backend API:** Flask, Flask-CORS
- **Frontend Dashboard:** React 18, Vite, React Router DOM, Tailwind CSS, GSAP, Axios

---

## 📂 Repository Structure

```text
├── SIH-PPT.pptx           # Official Smart India Hackathon Presentation Deck
├── Server/
│   ├── app.py             # Flask API server (/predict endpoint)
│   ├── Final_model.ipynb  # ML exploration, preprocessing & model training
│   ├── model.pkl          # Serialized production classifier
│   └── requirements.txt   # Python dependencies
└── Client/
    ├── src/
    │   ├── components/    # Prediction forms, charts & navigation components
    │   ├── App.jsx        # Route handling & state management
    │   └── main.jsx       # Entry point
    ├── package.json
    └── tailwind.config.js
```

---

## 🚀 Quickstart

### 1. Backend (Flask ML Server)

```bash
cd Server

# Create and activate virtual environment
python3 -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Start Flask API
python app.py
```
*The server will run at `http://127.0.0.1:5000`.*

### 2. Frontend (React Dashboard)

```bash
cd Client

# Install dependencies
npm install

# Start Vite development server
npm run dev
```
*Open `http://localhost:5173` in your browser.*

---

## 👥 Hackathon Team

Developed by **Team EduInsight** for **Smart India Hackathon 2023**.
