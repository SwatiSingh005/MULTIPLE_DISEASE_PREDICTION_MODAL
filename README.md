# 🧑‍⚕️ Multiple Disease Prediction System

A machine learning-powered web application built with **Streamlit** that predicts the likelihood of three major diseases — **Diabetes**, **Heart Disease**, and **Parkinson's Disease** — based on clinical input parameters.

---

## 📌 Table of Contents

- [Overview](#overview)
- [Demo](#demo)
- [Features](#features)
- [Diseases Covered](#diseases-covered)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Running the App](#running-the-app)
- [Model Details](#model-details)
- [Input Parameters](#input-parameters)
- [Screenshots](#screenshots)
- [Contributing](#contributing)
- [License](#license)

---

## 📖 Overview

The **Multiple Disease Prediction System** is an end-to-end machine learning project that enables users to get instant predictions about three critical health conditions through a clean, interactive web interface. Trained ML models are serialized and loaded at runtime to provide fast and accurate predictions without any backend server infrastructure.

---

## 🚀 Demo

> Run locally with:
```bash
streamlit run app.py
```

---

## ✨ Features

- 🔍 Predict **three diseases** from a single unified application
- 🧠 Pre-trained ML models loaded via `pickle` for instant inference
- 🖥️ Clean, responsive UI built with **Streamlit**
- 📋 Intuitive multi-column form layout for easy data entry
- ⚡ Real-time prediction with a single button click
- 🔒 Fully offline — no data is sent to any external server

---

## 🏥 Diseases Covered

| Disease | Algorithm Used | Dataset |
|---|---|---|
| Diabetes | Support Vector Machine (SVM) | PIMA Indians Diabetes Dataset |
| Heart Disease | Logistic Regression | Cleveland Heart Disease Dataset |
| Parkinson's Disease | Support Vector Machine (SVM) | UCI Parkinson's Dataset |

---

## 🛠️ Tech Stack

- **Language:** Python 3.x
- **Framework:** Streamlit
- **ML Libraries:** Scikit-learn, NumPy, Pandas
- **Model Serialization:** Pickle
- **UI Components:** streamlit-option-menu

---

## 📁 Project Structure

```
Multiple-Disease-Prediction-System/
│
├── app.py                          # Main Streamlit application
│
├── saved_models/
│   ├── diabetes_model.sav          # Trained diabetes prediction model
│   ├── heart_disease_model.sav     # Trained heart disease prediction model
│   └── parkinsons_model.sav        # Trained Parkinson's prediction model
│
├── notebooks/
│   ├── Multiple_disease_prediction_system_-_diabetes.ipynb
│   ├── Multiple_disease_prediction_system_-_heart.ipynb
│   └── Multiple_disease_prediction_system_-_Parkinsons.ipynb
│
├── requirements.txt
└── README.md
```

---

## ⚙️ Getting Started

### Prerequisites

- Python 3.8 or higher
- pip

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/multiple-disease-prediction-system.git
   cd multiple-disease-prediction-system
   ```

2. **Create a virtual environment** (recommended)
   ```bash
   python -m venv venv
   source venv/bin/activate        # On Windows: venv\Scripts\activate
   ```

3. **Install required packages**
   ```bash
   pip install -r requirements.txt
   ```

### Running the App

```bash
streamlit run app.py
```

The app will open automatically in your browser at `http://localhost:8501`.

---

## 🤖 Model Details

### Diabetes Prediction
- **Algorithm:** Support Vector Machine (SVM) with linear kernel
- **Training Accuracy:** ~78%
- **Dataset:** 768 samples, 8 features

### Heart Disease Prediction
- **Algorithm:** Logistic Regression
- **Training Accuracy:** ~85%
- **Dataset:** 303 samples, 13 features

### Parkinson's Disease Prediction
- **Algorithm:** Support Vector Machine (SVM)
- **Training Accuracy:** ~88%
- **Dataset:** 195 samples, 22 features

> **Note:** Actual accuracy may vary. Refer to the respective Jupyter notebooks for detailed evaluation metrics.

---

## 📝 Input Parameters

### Diabetes
| Parameter | Description |
|---|---|
| Pregnancies | Number of times pregnant |
| Glucose | Plasma glucose concentration (mg/dL) |
| Blood Pressure | Diastolic blood pressure (mm Hg) |
| Skin Thickness | Triceps skinfold thickness (mm) |
| Insulin | 2-hour serum insulin (µU/ml) |
| BMI | Body mass index (weight in kg / height in m²) |
| Diabetes Pedigree Function | Diabetes likelihood based on family history |
| Age | Age in years |

### Heart Disease
| Parameter | Description |
|---|---|
| Age | Age in years |
| Sex | 1 = male; 0 = female |
| Chest Pain Type | 0–3 (typical angina to asymptomatic) |
| Resting Blood Pressure | mm Hg |
| Serum Cholesterol | mg/dl |
| Fasting Blood Sugar | 1 if > 120 mg/dl, else 0 |
| Resting ECG | 0–2 |
| Max Heart Rate | BPM |
| Exercise Induced Angina | 1 = yes; 0 = no |
| ST Depression (Oldpeak) | Depression relative to rest |
| Slope | Slope of peak exercise ST segment |
| Major Vessels (CA) | 0–3 |
| Thal | 0 = normal; 1 = fixed defect; 2 = reversible defect |

### Parkinson's Disease
Uses 22 biomedical voice measurements including MDVP:Fo(Hz), Jitter(%), Shimmer, HNR, RPDE, DFA, spread1, spread2, D2, and PPE. Refer to the [UCI Parkinson's Dataset documentation](https://archive.ics.uci.edu/ml/datasets/parkinsons) for full descriptions.

---

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a new branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m 'Add your feature'`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Open a Pull Request

---

## ⚠️ Disclaimer

> This application is intended for **educational and research purposes only**. It is **not a substitute for professional medical advice, diagnosis, or treatment**. Always consult a qualified healthcare provider for any medical concerns.

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).

---

## 🙏 Acknowledgements

- [PIMA Indians Diabetes Dataset — Kaggle](https://www.kaggle.com/datasets/uciml/pima-indians-diabetes-database)
- [Cleveland Heart Disease Dataset — UCI ML Repository](https://archive.ics.uci.edu/ml/datasets/Heart+Disease)
- [Parkinson's Disease Dataset — UCI ML Repository](https://archive.ics.uci.edu/ml/datasets/parkinsons)
- [Streamlit Documentation](https://docs.streamlit.io/)

---

<p align="center">Made with ❤️ using Python & Streamlit</p>
