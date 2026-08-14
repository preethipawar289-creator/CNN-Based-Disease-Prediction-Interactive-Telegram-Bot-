# 🧠 CNN-Based Disease Prediction & Interactive Telegram Bot

## 📌 Project Overview

Developed a **Convolutional Neural Network (CNN)-based disease prediction system** that predicts disease classes from patient-reported symptoms.

The trained deep learning model was integrated with an interactive **Telegram chatbot using the TeleBot library**, allowing users to enter multiple symptoms and receive real-time disease predictions with confidence scores.

This project demonstrates an end-to-end application of **Python, data preprocessing, deep learning, multi-class classification, model evaluation, and chatbot integration** in healthcare analytics.

---

## 🎯 Objectives

- Develop a CNN model for symptom-based disease prediction.
- Perform data preprocessing and symptom feature encoding.
- Implement multi-class disease classification.
- Evaluate the model using standard classification metrics.
- Integrate the trained CNN model with a Telegram chatbot.
- Enable real-time symptom-based predictions through an interactive interface.

---

## 📊 Dataset

The project uses a publicly available **Disease Prediction from Symptoms** dataset.

The dataset consists of:

- **132 symptom-based input features**
- `prognosis` as the target variable
- Multiple disease classes
- Binary symptom indicators representing the presence or absence of symptoms

The dataset is automatically loaded in the Google Colab notebook.

---

## 🛠️ Technologies Used

 Category , Technologies 
 Programming :Python 
 Data Processing :Pandas, NumPy 
 Deep Learning :TensorFlow, Keras 
 Machine Learning: Scikit-learn 
 Visualization: Matplotlib, Seaborn 
 Chatbot : TeleBot / PyTelegramBotAPI 
 Platform :Google Colab 
 Version Control : GitHub 

---

## 🔬 Project Workflow

```text
Patient Symptoms
       ↓
Data Loading
       ↓
Data Preprocessing
       ↓
Symptom Encoding
       ↓
Train / Validation Split
       ↓
CNN Model Development
       ↓
Model Training
       ↓
Model Evaluation
       ↓
Trained CNN Model
       ↓
TeleBot Integration
       ↓
User Enters Symptoms
       ↓
Disease Prediction
       ↓
Prediction Results
