
<div align="center">

# 🦴 ArthoCare
### AI-Driven Mobile Application for Rheumatoid Arthritis Management

![Platform](https://img.shields.io/badge/Platform-Android-blue)
![Frontend](https://img.shields.io/badge/Frontend-React%20Native-61DAFB)
![Backend](https://img.shields.io/badge/Backend-Python-green)
![Status](https://img.shields.io/badge/Status-Completed-success)
![FAST-NUCES](https://img.shields.io/badge/Institution-FAST--NUCES%20Islamabad-red)

*Helping arthritis patients monitor joint mobility, anticipate flare-ups and manage their condition through smartphone-based assessments.*

</div>

---

## 📋 Table of Contents

- [About](#-about)
- [Problem Statement](#-problem-statement)
- [Features](#-features)
- [Prediction Pipeline](#-prediction-pipeline)
- [Tech Stack](#-tech-stack)
- [Architecture](#-architecture)
- [Performance Optimisation](#-performance-optimisation)
- [Testing and Evaluation](#-testing-and-evaluation)
- [Limitations and Future Work](#-limitations-and-future-work)
- [Team](#-team)
- [Project Outcome](#-project-outcome)

---

## 🏥 About

**ArthoCare** is a mobile application designed to support patients with rheumatoid arthritis (RA) through at-home joint mobility assessments, symptom monitoring and short-term flare-up risk prediction.

The application combines lifestyle and demographic information, camera-based joint assessments and environmental weather data to estimate individual flare-up risks over 24, 48 and 72-hour forecast horizons.

ArthoCare was developed as a three-person **Final Year Project (FYP)** at FAST-NUCES, Islamabad, from September 2025 to June 2026.

The application is a research prototype intended to support patient self-monitoring rather than replace professional medical diagnosis or treatment.

---

## ❓ Problem Statement

Rheumatoid arthritis patients experience unpredictable flare-ups that can cause increased pain, stiffness and reduced joint mobility.

Patients face several challenges:

- Limited access to specialised healthcare facilities.
- Difficulty anticipating flare-ups before symptoms intensify.
- Lack of accessible tools for measuring joint mobility at home.
- Difficulty monitoring symptoms between clinical appointments.
- Limited integration of lifestyle, environmental and biomechanical information into risk assessments.

ArthoCare aims to address these challenges through a unified mobile application that supports proactive condition management.

---

## ✨ Features

### 📷 RALens — Camera-Based Joint Assessment

- Smartphone camera-based range-of-motion (ROM) assessment.
- Body and hand landmark detection using MediaPipe.
- Joint angle computation using vector geometry.
- Automatic calibration and temporal smoothing.
- Visual positioning guides for joint examinations.
- Image preprocessing to improve landmark detection under challenging lighting conditions.
- Joint-specific vulnerability scoring based on mobility measurements.

### 🧬 Lifestyle and Demographic Risk Assessment

- Collection of demographic and lifestyle information.
- Population-level rheumatoid arthritis risk estimation.
- Symptom severity assessment using patient-reported outcomes.
- Two-stage logistic regression modelling.
- Incorporation of patient data collected in collaboration with the GIMES research institute.

### 🌦️ Weather-Based Flare Prediction

- Current and forecast weather data retrieved through the OpenWeatherMap API.
- Analysis of changes in temperature, humidity and atmospheric pressure.
- Integration of weather conditions with patient-reported symptoms.
- Flare-up risk estimation for 24, 48 and 72-hour forecast horizons.

### 📊 Risk Assessment and Dashboard

- Joint-specific flare risk estimation.
- Low, moderate and high-risk classifications.
- Visual representation of affected joints.
- Symptom logging and personalised risk summaries.
- Recommendations based on estimated risk levels.

---

## 🧠 Prediction Pipeline

ArthoCare uses multiple computational models to assess rheumatoid arthritis risk, symptom severity and short-term flare-up likelihood.

| Stage | Component | Approach |
|---|---|---|
| Stage 1 | Population Risk Screening | Logistic regression with SMOTEENN resampling, trained on NHANES 2011–2020 data |
| Stage 2 | Symptom Severity Assessment | L2-regularised logistic regression incorporating patient-reported outcomes |
| Stage 3 | Weather-Based Flare Prediction | Logistic regression using meteorological changes and symptom features |
| RALens | Joint Vulnerability Assessment | MediaPipe landmark detection, geometric angle computation and ROM-based scoring |
| Joint Fusion | Joint-Specific Flare Risk | Multiplicative combination of joint vulnerability and weather-based flare probability |

The lifestyle models estimate baseline rheumatoid arthritis risk and symptom severity, while the weather and RALens modules contribute to short-term joint-specific flare risk estimation.

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Mobile Frontend | React Native |
| Native Android Integration | Kotlin, Android SDK |
| Backend | Python, REST APIs |
| Machine Learning | Scikit-learn, Logistic Regression |
| Class Imbalance Handling | SMOTEENN, Imbalanced-learn |
| Computer Vision | MediaPipe, OpenCV |
| Numerical Computing | NumPy |
| Data Processing | Pandas |
| Database | Firebase, Supabase (PostgreSQL) |
| Authentication | Firebase Authentication |
| Weather Integration | OpenWeatherMap API |
| Development Tools | Android Studio |

---

## 🏗️ Architecture

```mermaid
flowchart TD
    A["Mobile Application<br/>React Native + Kotlin"]

    A --> B["Lifestyle and Symptom Data"]
    A --> C["RALens Camera Assessment"]
    A --> D["Location and Weather Data"]

    B --> E["Population Risk Model"]
    E --> F["Symptom Severity Model"]

    C --> G["MediaPipe + OpenCV"]
    G --> H["Joint Angle and ROM Computation"]
    H --> I["Joint Vulnerability Score"]

    D --> J["OpenWeatherMap API"]
    J --> K["Weather Feature Engineering"]
    K --> L["Weather-Based Flare Model"]

    I --> M["Joint Flare Risk Fusion"]
    L --> M

    F --> N["Backend API"]
    M --> N

    N <--> O["Firebase / Supabase"]
    N --> P["Risk Dashboard and Recommendations"]
    P --> A
```

The application follows a modular architecture in which individual prediction and assessment components are integrated through backend APIs.

---

## ⚡ Performance Optimisation

Several engineering challenges were encountered during the development of RALens, particularly around landmark detection reliability and computational efficiency.

### Landmark Detection

Poor lighting, dark clothing and partial joint occlusion affected landmark detection.

The following techniques were implemented:

- Contrast enhancement and histogram equalisation.
- Visual guides to help users position their joints correctly.
- Temporal smoothing to reduce fluctuations in landmark measurements.
- Calibration mechanisms to establish reference joint positions.

### Computational Efficiency

Repeatedly launching the computer vision script introduced substantial startup delays and computational overhead.

Optimisations included:

- Running the inference script as a persistent local API.
- Restricting frame processing to regions surrounding the target joint.
- Skipping selected video frames to reduce computational load.
- Reducing unnecessary processing during joint assessments.

---

## 🧪 Testing and Evaluation

The project incorporated module-level unit testing and end-to-end integration testing.

Testing covered:

- Joint angle computation and range-of-motion measurements.
- Landmark detection under challenging lighting conditions.
- Calibration and temporal smoothing.
- Model input handling and risk classification.
- Weather API integration.
- Joint risk fusion and dashboard integration.

The project used the NHANES dataset alongside patient data collected in collaboration with the GIMES research institute.

A preliminary end-to-end evaluation was conducted on three held-out patients, with flare outcomes assessed through clinical follow-up.

Although the evaluation demonstrated the functionality of the integrated pipeline, the limited sample size prevents broader conclusions about clinical effectiveness.

---

## 🔮 Limitations and Future Work

- Expanding patient datasets across different geographical regions.
- Collecting longitudinal patient data to improve personalised predictions.
- Improving landmark detection under variable lighting and occlusion.
- Further reducing mobile inference latency and resource consumption.
- Extending range-of-motion assessments to additional joints.
- Exploring temporal machine learning models for symptom forecasting.
- Integrating wearable devices for continuous monitoring.
- Conducting larger independent clinical evaluations.

---

## 👥 Team

| Team Member | Primary Contributions |
|---|---|
| Raja Hamza Asad | RALens development, database design, backend development, ML integration and performance optimisation |
| Umema Ashar | Lifestyle risk modelling, symptom severity modelling and patient data collection |
| Heer Lohana | Weather-based flare prediction, API integration, joint risk fusion and patient data collection |

### Project Supervision

**Dr. Faisal Cheema**

Department of Computer Science  
FAST-NUCES, Islamabad

---

## 🎓 Project Outcome

- Successfully developed and demonstrated an integrated mobile application prototype.
- Combined multiple prediction and computer vision components within a unified software system.
- Incorporated real patient data through collaboration with the GIMES research institute.
- Received an **A+ grade in both phases of the Final Year Project**.

---

<div align="center">
<sub>© 2026 ArthoCare Team | FAST-NUCES Islamabad | Final Year Project</sub>
</div>
