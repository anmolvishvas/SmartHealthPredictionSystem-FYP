# 🏥 Smart Health Prediction System

> **BSc Computer Science & Systems Engineering — Final Year Project**
> Middlesex University, Mauritius · Awarded **1st Class Honours**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white)
![HTML](https://img.shields.io/badge/HTML-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Machine Learning](https://img.shields.io/badge/Machine_Learning-Supervised_Learning-4CAF50?style=flat-square)

---

## 📋 Overview

The **Smart Health Prediction System** is a machine learning-powered web application that predicts disease risk based on patient symptoms and health indicators. Built as a final year project, it applies supervised learning classification techniques to provide intelligent, data-driven health risk assessments through an accessible web interface.

The system was recognised with **1st Class Honours** at Middlesex University, Mauritius.

---

## ✨ Features

- 🔍 **Disease Risk Classification** — Predicts likelihood of health conditions from input symptoms and indicators
- 🤖 **ML-Powered Predictions** — Trained supervised learning models using scikit-learn
- 🌐 **Web Interface** — Clean, responsive frontend for entering patient data and viewing results
- 📊 **Data Analysis** — Preprocessing and exploratory analysis of health datasets
- 🧪 **Model Testing Suite** — Dedicated test module for validating model accuracy and performance

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| **Language** | Python 3 |
| **ML / Data** | scikit-learn, NumPy, Pandas |
| **Web Backend** | Python (Flask / web framework) |
| **Frontend** | HTML5, CSS3, JavaScript |
| **Testing** | Dedicated test suite (`/Testing`) |

---

## 📁 Project Structure

```
SmartHealthPredictionSystem-FYP/
│
├── smartHealthPredictionSystem/   # Core application
│   ├── app.py                     # Main application entry point
│   ├── model/                     # Trained ML models
│   ├── static/                    # CSS, JS assets
│   └── templates/                 # HTML templates
│
├── Testing/                       # Model testing & validation
│
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

- Python 3.8+
- pip

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/anmolvishvas/SmartHealthPredictionSystem-FYP.git
cd SmartHealthPredictionSystem-FYP

# 2. Install dependencies
pip install -r requirements.txt

# 3. Run the application
cd smartHealthPredictionSystem
python app.py
```

Then open your browser at `http://localhost:5000`

---

## 🤖 Machine Learning Approach

The prediction engine is built around **supervised learning classification** using scikit-learn:

- **Data Preprocessing** — Cleaning, normalisation, and feature engineering on health datasets
- **Model Training** — Classification algorithms trained to identify disease risk patterns
- **Model Evaluation** — Accuracy, precision, recall, and F1-score used to validate performance
- **Prediction Pipeline** — User inputs are transformed through the same preprocessing pipeline before inference

---

## 🧪 Testing

A dedicated `Testing/` module covers:

- Unit tests for the prediction pipeline
- Model accuracy benchmarks
- Input validation and edge case handling

```bash
# Run tests
cd Testing
python -m pytest
```

---

## 📚 Academic Context

| Detail | Info |
|---|---|
| **Degree** | BSc (Hons) Computer Science & Systems Engineering |
| **Institution** | Middlesex University, Mauritius |
| **Year** | 2020 – 2023 |
| **Result** | 1st Class Honours |
| **Project Grade** | 1st Class |

---

## 👤 Author

**Anmol Vishvas** — Full-Stack Developer & Python Engineer

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/anmolvishvas)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/anmolvishvas)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:anmol23vishvas@gmail.com)

---

## 📄 License

This project was developed for academic purposes at Middlesex University, Mauritius.
