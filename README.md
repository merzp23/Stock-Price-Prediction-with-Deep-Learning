
> **Note:** Due to a loss of the original source files, this repository temporarily contains HTML exports of the notebooks. I'm working to restore the code and will update the repository as soon as possible.

# Stock Price Forecasting with Hybrid Deep Learning and Time‑Series Models (AWK)

This repository accompanies a study that forecasts the **next‑day closing price** of **American Water Works (AWK)** by combining **hybrid deep‑learning architectures** (e.g., CNN‑LSTM, CNN‑GRU, LSTM‑GRU) with **classical time‑series models** (ARIMA, Prophet). A **GAN** is also employed for data augmentation to improve robustness under noisy or limited data.

> **Why this repo has only HTML notebooks now?**  
> The original source notebooks were lost; temporary **HTML exports** are provided for transparency and review. Full, runnable code will be restored as soon as possible.

---

## 📌 TL;DR
- **Target:** Close(t+1) — predict the next trading day’s closing price.  
- **Best model (single‑step, AWK):** **CNN‑GRU** with MAE **1.85**, RMSE **3.13**, R² **0.9732**.  
- **Strong baseline:** **Prophet** (MAE **2.494**, RMSE **3.687**, R² **0.9632**).  
- **ARIMA** underperforms on this dataset (R² **−2.516**), highlighting non‑stationarity and nonlinearities.

---

## 1) Project Overview
Modern equity prices embody nonlinear dynamics that challenge linear models. We evaluate **hybrid RNN‑CNN** architectures alongside **ARIMA/Prophet** on AWK using both market technicals (OHLCV) and firm‑level fundamentals. A **GAN** augments training data and helps learn latent distributions of price movements.

### Models compared
- **Classical:** ARIMA, Prophet  
- **Hybrid Deep Learning:** CNN‑LSTM, CNN‑GRU, LSTM‑GRU *(GRU‑LSTM also discussed)*  
- **Generative:** GAN for **data augmentation** and distribution learning

### Evaluation
- **Metrics:** MAE, RMSE, R²  
- **Splits (as reported):** RNN/CNN models use **70/10/20** (train/val/test). GAN experiments use **80/20** (train/val).

---

## 2) Data
- **Sources**
  - **Yahoo Finance**: daily OHLCV for AWK  
  - **S&P 500 fundamentals** (2005–2022): profitability, liquidity, leverage ratios, etc.
- **Merged window (after filtering to AWK):** **2008‑04‑23 → 2020‑09‑30**  
- **Post‑merge shape:** **3,133 rows**, **25 attributes**  
- **Preprocessing highlights**
  - Normalized column names; removed special characters and spaces
  - **Missing values:** ROA imputed via **time‑aware linear interpolation**

---

## 3) Feature Engineering & Selection
We extend signals beyond OHLCV to capture trend, momentum, and volatility.

**Engineered groups**
- **Price/return dynamics:** `daily_variation`, `high_close_diff`, `low_open_diff`, `daily_return`, `close_pct_change`, `close_change`, `cumulative_return`
- **Rolling stats & bands:** `sma_7`, `std_7`, `sma_plus_2std`, `sma_minus_2std`, `ema_14`
- **Oscillators:** `rsi_14`, `stochastic_k`, `stochastic_d`
- **Momentum & volatility:** `macd`, `macd_signal`, `macd_hist`, `atr_14`
- **Directional movement:** `adx_14`, `plus_di_14`, `minus_di_14`

After engineering, we obtain **46 features** and **3,100 rows** (rolling windows drop).  
Feature selection uses **Pearson correlation filter**, then **Mutual Information (MI)** + **p‑value** screening.

**Final selected features (MI ≥ 2.0 & p ≤ 0.05):**  
`cumulative_return, close, adjusted_close, high, low, open, sma_7, sma_plus_2std, sma_minus_2std, ema_14, debtequity_ratio`

---

## 4) Results (AWK, next‑day close)
| Model       | MAE   | RMSE  | R²      |
|-------------|-------|-------|---------|
| ARIMA       | 30.5645 | 30.5645 | −2.516  |
| PROPHET     | 2.494 | 3.687 | 0.9632 |
| CNN‑LSTM    | 2.30  | 3.45  | 0.9626 |
| CNN‑GRU     | **1.85** | **3.13** | **0.9732** |
| LSTM‑GRU    | 2.74  | 3.95  | 0.9507 |
| GAN (aug)   | 2.777 | 4.024 | 0.9555 |

**Takeaways**
- **CNN‑GRU** attains the best overall accuracy for single‑step forecasting.  
- **Prophet** is a strong and interpretable baseline.  
- **ARIMA** struggles with non‑stationary, nonlinear behavior in this setting.

---
