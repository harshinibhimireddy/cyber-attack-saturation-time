# 🛡️ Cyber Attack Saturation Time Prediction using Machine Learning & Deep Learning

Predicting the **Time to Network Saturation** under different cyber attacks using Machine Learning and Deep Learning models.

## 📌 Overview

This project focuses on forecasting the **time required for a network to reach saturation** during cyber attacks. Instead of merely detecting attacks, the model estimates how long it will take before the network becomes overloaded, enabling earlier defensive actions.

The project is implemented in two stages:

- **Single Attack Prediction** (UDP Flood)
- **Unified Multi-Attack Prediction** (UDP, SYN, DNS, and NTP attacks)

Multiple regression models are trained and compared to determine the most accurate approach for time prediction.

---

## ✨ Features

- Data preprocessing and cleaning
- Feature engineering
- Timestamp-based traffic analysis
- Network saturation estimation
- Single attack prediction
- Multi-attack unified prediction
- Performance comparison of multiple ML/DL models
- Visualization of evaluation metrics

---

## 📂 Dataset

The project uses network traffic datasets containing both benign traffic and various DDoS attack types.

Attack categories include:

- UDP Flood
- SYN Flood
- DNS Flood
- NTP Flood

Selected network flow features include:

- Timestamp
- Flow Bytes/s
- Flow Packets/s
- Total Forward Packets
- Total Backward Packets
- Packet Length Statistics
- Flow Duration
- Active/Idle Time
- And other traffic-related features

---

## ⚙️ Workflow

1. Load network traffic datasets
2. Clean and preprocess data
3. Convert timestamps
4. Generate network saturation labels
5. Calculate Time to Saturation
6. Split into training and testing datasets
7. Standardize features
8. Train regression models
9. Evaluate performance
10. Compare models using visualization

---

## 🤖 Models Implemented

### Machine Learning

- Linear Regression
- Gradient Boosting Regressor

### Deep Learning

- LSTM (Long Short-Term Memory)
- GRU (Gated Recurrent Unit)

---

## 📊 Evaluation Metrics

The models are evaluated using:

- Mean Absolute Error (MAE)
- Root Mean Square Error (RMSE)
- Median Absolute Error

Comparison charts are generated for each metric.

---

## 📈 Results

The project compares all models based on prediction accuracy.

Deep learning models (LSTM and GRU) are designed to capture temporal traffic patterns, while Gradient Boosting provides a strong machine learning baseline.

Performance is visualized through:

- MAE Comparison
- RMSE Comparison
- Median AE Comparison

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- TensorFlow / Keras
- Matplotlib
- Jupyter Notebook

---

## 📁 Project Structure

```
Cyber-Attack-Saturation-Prediction/
│
├── cyber-project.ipynb
├── README.md
└── dataset/
```

---

## 🚀 Future Improvements

- Real-time network monitoring
- Additional attack categories
- Transformer-based sequence models
- Explainable AI (SHAP/LIME)
- Deployment using Flask or FastAPI
- Live prediction dashboard

---

## 📚 Applications

- Network Security Monitoring
- Intrusion Prevention Systems
- SOC (Security Operations Center)
- Early Warning Systems
- Cybersecurity Research


---

## ⭐ If you found this project useful, consider giving it a star!
