# 📈 Stock Price Prediction Using RNN & Deep Learning Architectures

![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange)
![Status](https://img.shields.io/badge/Status-Completed-success)

## 📜 Abstract
Stock market data is highly volatile and non-linear, making accurate prediction a significant challenge. This project implements and compares **5 distinct Machine Learning & Deep Learning architectures** to forecast the closing price of **Apple Inc. (AAPL)** stock. We evaluate the performance of Simple RNN, LSTM, GRU, Bi-LSTM, and Random Forest using historical data fetched via the Yahoo Finance API.

Our analysis demonstrates that **GRU (Gated Recurrent Unit)** and **Random Forest** provide the most accurate predictions, outperforming standard RNNs in handling time-series dependencies.

---

## 🚀 Features
* **Real-Time Data Collection:** Automated fetching of stock data using `yfinance` API.
* **Advanced Preprocessing:** Min-Max Normalization and Time-Series Sequence Generation (60-day lookback).
* **Multi-Model Comparison:** Implementation of 5 different algorithms:
    1.  Simple RNN
    2.  LSTM (Long Short-Term Memory)
    3.  GRU (Gated Recurrent Unit)
    4.  Bi-Directional LSTM
    5.  Random Forest Regressor (Baseline)
* **Visualization:** Comprehensive graphs comparing predicted prices vs. actual market trends.

---

## 🛠️ Tech Stack
* **Language:** Python
* **Deep Learning:** TensorFlow, Keras
* **Machine Learning:** Scikit-Learn
* **Data Processing:** Pandas, NumPy
* **Visualization:** Matplotlib
* **Data Source:** Yahoo Finance (`yfinance`)

---

## 📊 Model Performance Results
We evaluated models based on **RMSE** (Root Mean Square Error) and **R² Score**.

| Model | RMSE | R² Score | Performance |
| :--- | :--- | :--- | :--- |
| **Random Forest** | **2.68** | **0.91** | 🏆 **Best Baseline** |
| **GRU** | **2.86** | **0.90** | 🚀 **Best Deep Learning** |
| LSTM | 4.92 | 0.70 | Moderate |
| Bi-LSTM | 6.31 | 0.52 | Low |
| Simple RNN | 8.13 | 0.20 | Poor |

> **Insight:** While Random Forest achieved the highest numerical accuracy, the **GRU model** proved to be the most efficient Deep Learning architecture, effectively capturing long-term dependencies with lower computational cost than Bi-LSTM.

---

## ⚙️ Installation & Usage

1.  **Clone the Repository**
    ```bash
    git clone [https://github.com/your-username/stock-price-prediction.git](https://github.com/your-username/stock-price-prediction.git)
    cd stock-price-prediction
    ```

2.  **Install Dependencies**
    ```bash
    pip install numpy pandas yfinance scikit-learn matplotlib tensorflow
    ```

3.  **Run the Notebook**
    Open `Stock_Price_Prediction.ipynb` in Jupyter Notebook or Google Colab and run all cells.

---

## 📚 Bibliography & Research Papers
This project is based on the following research:
1.  *Stock Market Prediction Using LSTM Recurrent Neural Network* (Moghar & Hamiche, 2020).
2.  *Hyperparameter-Optimized RNN, LSTM, and GRU Models for Airline Stock Price Prediction* (MDPI, 2024).
3.  *Stock Price Prediction using Recurrent Neural Network and Long-Short Term Memory* (IJERT, 2024).

---

## 👥 Team Members
* **Anuj Agarwal**
* **Pratik Upadhyay**
* **Gourab Sen**

---

## 📝 License
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
