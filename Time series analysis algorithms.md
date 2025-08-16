# 📊 Time Series Analysis – Algorithms & Methods

Time series analysis is the study of data points collected over time to identify **patterns** (trend, seasonality, cyclicity, noise) and **forecast future values**.

---

## 🔹 1. Classical Statistical Models
- **AR (AutoRegressive):** Predicts using past values. Best for stationary series.  
- **MA (Moving Average):** Uses past errors/shocks. Captures short-term noise.  
- **ARMA:** AR + MA for stationary series.  
- **ARIMA:** Handles non-stationary data via differencing.  
- **SARIMA:** ARIMA + seasonality.  
- **VAR (Vector AutoRegression):** Multivariate version of AR.  
- **ETS / Holt-Winters:** Exponential smoothing for level, trend, seasonality.  
- **Kalman Filter (State-Space):** Recursive estimation for noisy/dynamic systems.  

---

## 🔹 2. Decomposition Techniques
- **Classical Decomposition:** Splits into trend + seasonality + residual.  
- **STL (Seasonal-Trend decomposition using LOESS):** Handles complex non-linear seasonality.  
- **Fourier Transform:** Frequency domain analysis (periodic cycles).  
- **Wavelet Transform:** Time + frequency analysis, useful for high-frequency signals.  

---

## 🔹 3. Machine Learning Models
- **Regression (Lag-based):** Uses lag features for forecasting.  
- **Tree-based Models (RF, XGBoost, LightGBM, CatBoost):** Handle nonlinear dependencies.  
- **Support Vector Regression (SVR):** Works well on small nonlinear datasets.  

---

## 🔹 4. Deep Learning Models
- **RNN (Recurrent Neural Networks):** Learns sequential dependencies.  
- **LSTM (Long Short-Term Memory):** Captures long-term dependencies.  
- **GRU (Gated Recurrent Unit):** Lightweight version of LSTM.  
- **CNN (1D Convolutions):** Extracts local temporal features.  
- **Transformers (TFT, Informer, etc.):** Attention-based, state-of-the-art for long sequences.  
- **N-BEATS:** Neural forecasting model, interpretable + powerful.  

---

## 📊 Comparison Table

| Algorithm / Method       | Purpose | Best Use Case | Strengths | Limitations |
|--------------------------|---------|---------------|-----------|-------------|
| **AR** (AutoRegressive) | Past values → forecast | Stationary short-memory series | Simple, interpretable | Fails on non-stationary/seasonal |
| **MA** (Moving Average) | Past errors → forecast | Noise modeling | Good for shocks | Weak for long-term |
| **ARMA** | AR + MA | Stationary, no seasonality | Balanced | Stationary only |
| **ARIMA** | Differencing + ARMA | General-purpose | Handles trends | Weak on seasonality |
| **SARIMA** | Seasonal ARIMA | Trend + seasonality | Captures both | Parameter-heavy |
| **VAR** | Multivariate AR | Multiple interacting series | Models cross-series effects | Needs lots of data |
| **ETS / Holt-Winters** | Exponential smoothing | Seasonal retail, weather | Simple & effective | Poor with sudden shocks |
| **Kalman Filter** | State-space estimation | Dynamic systems, finance | Handles hidden states | Hard to tune |
| **Classical Decomposition** | Trend + Seasonality + Residual | Exploratory analysis | Easy to interpret | Limited flexibility |
| **STL Decomposition** | Flexible LOESS decomposition | Complex seasonality | Nonlinear trends | Computationally heavy |
| **Fourier Transform** | Frequency analysis | Cyclical/economic cycles | Detects periodicity | No time localization |
| **Wavelet Transform** | Time + frequency analysis | High-frequency signals | Local + global patterns | Complex |
| **Regression (Lag-based)** | Lagged features | Simple ML forecasting | Flexible | No auto seasonality |
| **Tree Models (RF, XGB, LGBM)** | Nonlinear dependencies | Large datasets | Strong predictive power | Feature engineering needed |
| **SVR** | Nonlinear regression | Small nonlinear datasets | Robust | Doesn’t scale |
| **RNN** | Sequential modeling | Dependent sequences | Learns automatically | Vanishing gradient issue |
| **LSTM** | Long-term memory | Long sequences | Great for trends | Needs large data |
| **GRU** | Lightweight memory | Faster LSTM alternative | Efficient | Less expressive |
| **CNN (1D)** | Local feature extraction | Short-term, high-frequency | Good for local patterns | Weak for long memory |
| **Transformers** | Attention-based | Complex long sequences | SOTA accuracy | Heavy compute |
| **N-BEATS** | Deep learning forecast | General-purpose | Interpretable & powerful | Still new |

---

## ✅ Quick Guide to Choosing
- **Short/simple series:** ARIMA / ETS  
- **Seasonal data:** SARIMA / Holt-Winters / STL  
- **Multivariate:** VAR / LSTM / Transformers  
- **Nonlinear patterns:** XGBoost / LSTM / Transformers  
- **Exploratory:** Decomposition / Fourier / Wavelets  
