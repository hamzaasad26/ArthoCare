<div align="center">

# 🦴 Arthocare
### AI-Driven Medical Application for Arthritis Management

[![Platform](https://img.shields.io/badge/Platform-Android%20%7C%20iOS-blue)](https://github.com/HEERHARISH1/arthocare)
[![ML Model](https://img.shields.io/badge/ML%20Accuracy-85%25%2B-green)](https://github.com/HEERHARISH1/arthocare)
[![License](https://img.shields.io/badge/License-MIT-yellow)](LICENSE)
[![Status](https://img.shields.io/badge/Status-In%20Development-orange)](https://github.com/HEERHARISH1/arthocare)
[![FAST-NUCES](https://img.shields.io/badge/Institution-FAST--NUCES%20Islamabad-red)](https://isb.nu.edu.pk/)

*Empowering arthritis patients with AI-powered self-monitoring, early detection, and personalized care — right from their smartphone.*

</div>

---

## 📋 Table of Contents

- [About](#-about)
- [Problem Statement](#-problem-statement)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Architecture](#-architecture)
- [Installation](#-installation)
- [Team](#-team)
- [Project Supervision](#-project-supervision)
- [Project Timeline](#-project-timeline)
- [Current Status](#-current-status)
- [Future Enhancements](#-future-enhancements)
- [Known Issues](#-known-issues)
- [Contributing](#-contributing)
- [License](#-license)
- [Acknowledgments](#-acknowledgments)
- [Contact](#-contact--support)

---

## 🏥 About

**Arthocare** is an AI-powered mobile application (Android/iOS) designed to provide end-to-end clinical support for arthritis patients. It leverages computer vision and machine learning to analyze joint images, detect inflammation levels, track symptom progression, deliver personalized exercise recommendations, and manage medication reminders — all from a smartphone.

This is a **Final Year Project (FYP)** developed at FAST-NUCES, Islamabad (September 2025 – June 2026).

---

## ❓ Problem Statement

Arthritis patients face significant challenges in:
- **Early detection** — lack of accessible diagnostic tools outside clinics
- **Severity monitoring** — no easy way to track disease progression at home
- **Daily management** — difficulty maintaining exercise routines and medication schedules
- **Doctor communication** — limited structured data sharing with healthcare providers

Existing solutions lack AI-driven personalized care and real-time symptom tracking via mobile platforms, especially for underserved communities.

---

## ✨ Features

### 🤖 AI-Powered Joint Analysis
- Computer vision model trained on medical imaging datasets
- Real-time inflammation detection from smartphone camera
- Severity classification: **Mild · Moderate · Severe**
- TensorFlow Lite integration for on-device (edge) inference

### 📊 Symptom Tracking Dashboard
- Daily pain level monitoring
- Movement range tracking
- Visual analytics and trend graphs
- Data export for sharing with doctors

### 💊 Personalized Care Recommendations
- ML-based exercise suggestions tailored to severity level
- Medication reminders with dosage tracking
- Diet recommendations based on user profile

### 🩺 Doctor-Patient Communication
- Secure data sharing with healthcare providers
- Appointment scheduling and reminders
- Progress report generation

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| **Mobile Frontend** | React Native |
| **ML Model** | TensorFlow, TensorFlow Lite, MobileNetV2 (Transfer Learning) |
| **Computer Vision** | OpenCV, CNN for joint image classification |
| **Backend API** | Flask (Python) |
| **Database** | Firebase (cloud), SQLite (local) |
| **Authentication** | Firebase Auth |
| **Deployment** | On-device inference (TensorFlow Lite) |
| **Other Tools** | Android Studio, Python, Kotlin |

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────┐
│              Mobile App (React Native)       │
│  ┌──────────┐  ┌──────────┐  ┌───────────┐  │
│  │ Joint    │  │Symptom   │  │Medication │  │
│  │ Scanner  │  │Tracker   │  │Reminders  │  │
│  └────┬─────┘  └────┬─────┘  └─────┬─────┘  │
└───────┼─────────────┼──────────────┼─────────┘
        │             │              │
        ▼             ▼              ▼
┌───────────────────────────────────────────┐
│           Flask REST API (Backend)         │
│  ┌──────────────┐    ┌───────────────────┐ │
│  │ CV Pipeline  │    │  Firebase (Auth + │ │
│  │ (OpenCV +    │    │  Cloud Storage)   │ │
│  │  TFLite)     │    └───────────────────┘ │
│  └──────────────┘                          │
└───────────────────────────────────────────┘
        │
        ▼
┌───────────────────────────────────────────┐
│         ML Model (TensorFlow Lite)         │
│  CNN + MobileNetV2 — 85%+ Accuracy         │
│  Severity: Mild | Moderate | Severe        │
└───────────────────────────────────────────┘
```

---

## ⚙️ Installation

### Prerequisites
- Node.js >= 16
- Python >= 3.9
- Android Studio / Xcode
- Firebase account
- React Native CLI


### Backend Setup (Flask API)
```bash
cd backend
pip install -r requirements.txt
python app.py
```

### Mobile App Setup (React Native)
```bash
cd mobile
npm install
npx react-native run-android   # For Android
npx react-native run-ios       # For iOS
```

### Environment Variables
Create a `.env` file in `/backend`:
```
FIREBASE_API_KEY=your_key
FIREBASE_PROJECT_ID=your_project_id
MODEL_PATH=./models/arthocare_model.tflite
```




---

<div align="center">
<sub>© 2026 Arthocare Team | FAST-NUCES Islamabad | Final Year Project</sub>
</div>
