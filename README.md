# Graph-Based LSTM Stock Price Prediction

This project presents a **Graph-Based Long Short-Term Memory (GCN-LSTM)** framework for multi-stock price prediction.  
The model combines time-series learning with graph-based relational modeling to forecast next-day closing prices more accurately and stably than traditional approaches.

---

## 📊 Dataset
The dataset consists of historical daily closing prices of three major technology stocks:
- Apple (AAPL)
- Nvidia (NVDA)
- Google (GOOGL)

Each stock is independently normalized using Min–Max normalization.  
Sliding window sequences of **30 days** are constructed to predict the next-day closing price for all stocks.

---

## 🧠 Model Architecture
The proposed model integrates two key components:

- **Graph Convolutional Network (GCN):**  
  A fully connected graph is constructed to capture inter-stock relationships at each time step and generate relational embeddings.

- **Long Short-Term Memory (LSTM):**  
  Sequential graph embeddings are passed to an LSTM network to learn temporal dependencies across time.

This hybrid architecture enables the model to capture both **spatial (inter-stock)** and **temporal** patterns.

---

## ⚙️ Training Configuration
- Optimizer: Adam  
- Loss Function: Mean Squared Error (MSE)  
- Train/Test Split: 80% / 20%  
- Evaluation Metrics:
  - MSE
  - RMSE
  - MAPE

---

## 📈 Results
The Graph-Based LSTM model demonstrates improved stability and prediction accuracy compared to:
- ARIMA
- Single-stock LSTM models

Predicted outputs and evaluation results are available in the Excel file included in this repository.

---

## 📂 Repository Structure

---

## 👩‍💻 Team
This project was developed as part of an academic course under the supervision of **Dr. Padmaja**.

Team Members:
- Jumana AlDurayhim  
- Reema Alsaeed  
- Jawhara Alhaqbani  

---

## ✅ Notes
This repository is intended for academic and educational purposes.  
All experiments and results are fully reproducible using the provided notebook.
