# 🎬 OTT Churn Prediction and Retention System

## 📌 Overview

The **OTT Churn Prediction and Retention System** is a full-stack machine learning application designed to help OTT platforms identify users who are likely to cancel their subscriptions and take proactive retention measures.

The system analyzes customer behavior patterns, predicts churn risk using **XGBoost**, classifies users into different churn levels, and recommends personalized retention strategies.

---

## 🚀 Problem Statement

OTT platforms face significant customer churn due to increasing competition and multiple subscription choices. Traditional churn prediction systems often:

* Focus only on binary churn prediction (Churn / Non-Churn)
* Struggle with imbalanced datasets
* Lack personalized retention strategies
* Are not integrated into complete web-based applications

This project addresses these challenges by providing a multi-level churn prediction and retention framework.

---

## 🎯 Objectives

* Predict customer churn using Machine Learning.
* Classify users into:

  * 🔴 High Churn Risk
  * 🟡 Medium Churn Risk
  * 🟢 Low Churn Risk
* Provide targeted retention offers.
* Build a scalable full-stack web application.
* Support data-driven decision making for OTT platforms.

---

## 🏗️ System Architecture

### Frontend

* React.js
* Context API
* Responsive User Dashboard
* Admin Dashboard

### Backend

* Node.js
* Express.js
* FastAPI

### Database

* MongoDB

### Machine Learning

* Python
* Scikit-Learn
* XGBoost
* SMOTE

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

* Missing value handling
* Feature encoding
* Data cleaning
* Feature normalization

### 3. Class Imbalance Handling

The dataset is balanced using **SMOTE (Synthetic Minority Oversampling Technique)** to improve churn detection.

### 4. Feature Selection

Important features affecting churn are identified to improve prediction accuracy.

### 5. Model Training

Multiple algorithms were evaluated:

* Logistic Regression
* Decision Tree
* Random Forest
* XGBoost

### 6. Final Model Selection

**XGBoost** was selected because it:

* Handles complex non-linear relationships
* Performs well on imbalanced datasets
* Provides higher accuracy and generalization performance

### 7. Churn Classification

Users are categorized into:

| Churn Level | Risk                        |
| ----------- | --------------------------- |
| High        | High probability of leaving |
| Medium      | Moderate risk               |
| Low         | Low probability of leaving  |

---

## 🎁 Retention Strategy

### High Churn Users

* Premium discounts
* Exclusive subscription offers
* Personalized engagement campaigns

### Medium Churn Users

* Standard promotional offers
* Renewal reminders

### Low Churn Users

* Loyalty programs
* Trust-based retention strategies

---

## ✨ Key Features

* User Authentication
* Admin Authentication
* Churn Risk Prediction
* Multi-Level Churn Classification
* Personalized Retention Strategies
* Dashboard Analytics
* MongoDB Integration
* RESTful APIs
* Machine Learning Integration

---

## 🛠️ Technology Stack

| Category         | Technologies                 |
| ---------------- | ---------------------------- |
| Frontend         | React.js, CSS                |
| Backend          | Node.js, Express.js          |
| ML Service       | FastAPI, Python              |
| Database         | MongoDB                      |
| Machine Learning | XGBoost, Scikit-Learn, SMOTE |
| Version Control  | Git, GitHub                  |

---

## 📂 Project Structure

```text
mern-churn/
├── frontend/
│   ├── src/
│   ├── public/
│   └── package.json
│
├── backend/
│   ├── routes/
│   ├── models/
│   └── server.js
│
├── ml-service/
│   ├── routes/
│   ├── schemas/
│   ├── utils/
│   ├── main.py
│   └── requirements.txt
│
└── README.md
```

---

## 📊 Expected Outcomes

* Improved churn prediction accuracy.
* Early identification of at-risk customers.
* Personalized retention campaigns.
* Reduced customer attrition.
* Better business decision-making for OTT platforms.

---

## 🔮 Future Enhancements

* Real-time churn prediction APIs
* Deep Learning-based churn models
* Personalized content recommendation system
* Mobile application support
* Cloud deployment and scalability improvements

---

## 👩‍💻 Authors

Developed as a Machine Learning and Full Stack Development project focused on OTT customer retention and churn analytics.

---

## 📜 License

This project is developed for academic and learning purposes.
