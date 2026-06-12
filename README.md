# 🎬 OTT Churn Prediction and Retention System

A Machine Learning-powered full-stack web application that predicts customer churn for OTT platforms and provides personalized retention strategies. The system uses **XGBoost**, **SMOTE**, **FastAPI**, **MongoDB**, and the **MERN Stack** to identify users at risk of leaving and help businesses improve customer retention.

---

## 📌 Overview

OTT platforms such as Netflix, Amazon Prime Video, and Disney+ face significant customer churn due to increasing competition and multiple subscription options.

This project leverages Machine Learning to analyze user behavior, predict churn probability, classify customers into risk levels, and recommend retention actions before users cancel their subscriptions.

---

## 🚀 Problem Statement

Traditional churn prediction systems often:

* Focus only on binary classification (Churn / Non-Churn)
* Struggle with imbalanced datasets
* Lack personalized retention strategies
* Are not integrated with complete web applications

This project addresses these challenges through a multi-level churn prediction and retention framework.

---

## 🎯 Objectives

* Predict customer churn using Machine Learning.
* Classify users into:

  * 🔴 High Churn Risk
  * 🟡 Medium Churn Risk
  * 🟢 Low Churn Risk
* Provide targeted retention offers.
* Build a scalable full-stack application.
* Support data-driven business decision making.

---

## ✨ Key Features

* User Authentication
* Admin Authentication
* Churn Risk Prediction
* Multi-Level Churn Classification
* Personalized Retention Strategies
* Dashboard Analytics
* MongoDB Integration
* REST APIs
* Machine Learning Integration
* FastAPI-Based Prediction Service

---

## 🏗️ System Architecture

### Frontend

* React.js
* Context API
* Responsive UI
* User Dashboard
* Admin Dashboard

### Backend

* Node.js
* Express.js
* JWT Authentication

### ML Service

* FastAPI
* Python
* Scikit-Learn
* XGBoost

### Database

* MongoDB

---

## 🤖 Machine Learning Workflow

### 1. Data Collection

Customer data is collected from an OTT churn dataset containing:

* Watch Time
* Subscription Duration
* Login Frequency
* Payment History
* User Activity Metrics

### 2. Data Preprocessing

* Missing Value Handling
* Data Cleaning
* Feature Encoding
* Feature Normalization

### 3. Class Imbalance Handling

The dataset is balanced using:

**SMOTE (Synthetic Minority Oversampling Technique)**

This improves the model's ability to detect churn users.

### 4. Feature Selection

Important features influencing churn are identified to improve model performance and reduce noise.

### 5. Model Training

The following algorithms were evaluated:

* Logistic Regression
* Decision Tree
* Random Forest
* XGBoost

### 6. Model Selection

**XGBoost** was selected as the final model because:

* Handles complex non-linear relationships
* Performs well on imbalanced datasets
* Provides higher accuracy
* Offers better generalization

### 7. Churn Classification

Users are categorized into:

| Churn Level | Risk                        |
| ----------- | --------------------------- |
| High        | High probability of leaving |
| Medium      | Moderate risk               |
| Low         | Low probability of leaving  |

### 8. Retention Strategy

#### 🔴 High Churn Users

* Premium discounts
* Exclusive subscription offers
* Personalized campaigns

#### 🟡 Medium Churn Users

* Standard promotional offers
* Renewal reminders

#### 🟢 Low Churn Users

* Loyalty rewards
* Trust-based retention strategies

---

## 🛠️ Technology Stack

| Category         | Technologies                 |
| ---------------- | ---------------------------- |
| Frontend         | React.js, CSS                |
| Backend          | Node.js, Express.js          |
| ML Service       | FastAPI, Python              |
| Database         | MongoDB                      |
| Machine Learning | XGBoost, Scikit-Learn, SMOTE |
| Authentication   | JWT                          |
| Version Control  | Git, GitHub                  |

---

## 📂 Project Structure

```text
mern-churn/
│
├── frontend/
│   ├── src/
│   ├── public/
│   └── package.json
│
├── backend/
│   ├── routes/
│   ├── models/
│   ├── middleware/
│   └── server.js
│
├── ml-service/
│   ├── routes/
│   ├── schemas/
│   ├── utils/
│   ├── main.py
│   └── requirements.txt
│
├── .gitignore
└── README.md
```

---

## ⚙️ Installation & Setup

### Clone Repository

```bash
git clone https://github.com/your-username/ott-churn-prediction.git
cd ott-churn-prediction
```

---

### Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

Frontend runs on:

```text
http://localhost:5173
```

---

### Backend Setup

```bash
cd backend
npm install
npm start
```

Backend runs on:

```text
http://localhost:5000
```

---

### ML Service Setup

```bash
cd ml-service

python -m venv venv

# Windows
venv\Scripts\activate

pip install -r requirements.txt

uvicorn main:app --reload --port 8000
```

FastAPI runs on:

```text
http://localhost:8000
```

Swagger Documentation:

```text
http://localhost:8000/docs
```

---

## ▶️ Running the Application

| Service    | Command                               |
| ---------- | ------------------------------------- |
| Frontend   | npm run dev                           |
| Backend    | npm start                             |
| ML Service | uvicorn main:app --reload --port 8000 |

---

## 📊 Expected Outcomes

* Improved churn prediction accuracy.
* Early identification of at-risk customers.
* Reduced customer attrition.
* Personalized retention campaigns.
* Better business decision-making.

---

## 🔮 Future Enhancements

* Real-Time Churn Prediction
* Deep Learning Models
* Recommendation System Integration
* Mobile Application Support
* Cloud Deployment
* Advanced Analytics Dashboard

---

## 📸 Screenshots

Add screenshots here:

* Home Page
* User Dashboard
* Admin Dashboard
* Churn Prediction Result
* FastAPI Swagger Documentation

---

## 👩‍💻 Author

### Meghana Ponna

B.Tech Student | Full Stack Developer | Machine Learning Enthusiast

This project was developed to predict OTT customer churn using Machine Learning and provide targeted retention strategies through a full-stack web application.

GitHub: https://github.com/MeghanaPonna

LinkedIn: https://www.linkedin.com/in/meghana-ponna

---

## 📜 License

This project is developed for educational and academic purposes.
