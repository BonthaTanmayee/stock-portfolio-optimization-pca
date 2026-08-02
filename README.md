# 📈 Stock Portfolio Optimisation using PCA, Mean-Variance Analysis & Lagrangian Methods

A mathematical finance project that applies **Modern Portfolio Theory (Markowitz)**, **Principal Component Analysis (PCA)**, and **Lagrangian Optimization** to construct an optimal stock portfolio using historical market data.

The project combines concepts from **Linear Algebra, Statistics, Convex Optimization, and Machine Learning** to analyze financial markets and build efficient investment portfolios.

---

## 📖 Project Overview

This project focuses on optimizing a portfolio of **10 diversified stocks** by minimizing portfolio risk while maximizing expected return.

The workflow includes:

- Historical stock data collection using Yahoo Finance
- Data preprocessing and log-return computation
- Exploratory Data Analysis (EDA)
- Principal Component Analysis (PCA)
- Mean-Variance Portfolio Optimization
- Efficient Frontier Construction
- Global Minimum Variance Portfolio
- Maximum Sharpe Ratio (Tangency Portfolio)
- Long-only (No Short Selling) Optimization
- Rolling Window Backtesting
- Comparison between Sample Covariance and PCA Factor Model

---

## 🎯 Objectives

- Download and preprocess 9 years (2015–2024) of stock market data.
- Compute expected returns and covariance matrix.
- Apply PCA to identify dominant market risk factors.
- Construct the Efficient Frontier.
- Derive the analytical solution using Lagrange Multipliers.
- Build Global Minimum Variance and Tangency portfolios.
- Implement long-only portfolio optimization.
- Evaluate portfolio performance using rolling-window backtesting.
- Compare PCA-based covariance estimation with the sample covariance matrix.

---

## 📊 Dataset

Historical daily adjusted closing prices were collected using the **Yahoo Finance API** via the `yfinance` library.

**Time Period**

- January 2015 – January 2024

### Selected Assets

| Ticker | Company |
|---------|----------|
| AAPL | Apple |
| MSFT | Microsoft |
| GOOGL | Alphabet |
| JPM | JPMorgan Chase |
| XOM | Exxon Mobil |
| JNJ | Johnson & Johnson |
| PG | Procter & Gamble |
| GLD | SPDR Gold ETF |
| TCS.NS | Tata Consultancy Services |
| INFY.NS | Infosys |

---

## 🛠 Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- SciPy
- Scikit-learn
- CVXPY
- yfinance

---

## 📚 Mathematical Concepts

- Mean-Variance Optimization
- Modern Portfolio Theory
- Principal Component Analysis (PCA)
- Singular Value Decomposition (SVD)
- Covariance Matrix Analysis
- Lagrange Multipliers
- Quadratic Programming
- Efficient Frontier
- Sharpe Ratio
- Capital Market Line

---

## 📈 Project Workflow

```
Historical Stock Data
        │
        ▼
 Data Preprocessing
        │
        ▼
 Exploratory Data Analysis
        │
        ▼
 Principal Component Analysis
        │
        ▼
 Covariance Matrix Construction
        │
        ▼
 Mean-Variance Optimization
        │
        ▼
 Efficient Frontier
        │
        ▼
 Portfolio Selection
        │
        ▼
 Rolling Window Backtesting
        │
        ▼
 Performance Evaluation
```

---

## 📊 Key Results

- PCA identified the dominant market risk factors.
- Seven principal components explained over **90% of the total variance**.
- Analytical Lagrangian optimization successfully generated the Efficient Frontier.
- The Tangency Portfolio achieved the highest risk-adjusted return.
- PCA-based covariance estimation produced more stable portfolio weights and improved out-of-sample performance compared to the sample covariance matrix.

---

## 📁 Project Structure

```
.
├── data/
├── notebooks/
├── src/
├── figures/
├── FINAL REPORT[ML].pdf
├── requirements.txt
└── README.md
```

---

## 🚀 Installation

Clone the repository

```bash
git clone https://github.com/yourusername/Stock-Portfolio-Optimisation.git
```

Move into the project directory

```bash
cd Stock-Portfolio-Optimisation
```

Install dependencies

```bash
pip install -r requirements.txt
```

---

## ▶️ Run

Execute the Python script

```bash
python main.py
```

or run the Jupyter notebook if provided.

---

## 📌 Future Improvements

- Black-Litterman Portfolio Model
- Robust Portfolio Optimization
- CVaR Optimization
- Hidden Markov Models for Market Regimes
- Deep Learning-based Factor Models
- Transaction Cost Optimization

---

## 📄 Report

The complete project report is included in this repository:

**FINAL REPORT[ML].pdf**
---

## 📚 References

- Deisenroth, M. P., Faisal, A. A., & Ong, C. S. *Mathematics for Machine Learning*
- Harry Markowitz (1952), *Portfolio Selection*
- William F. Sharpe (1964), *Capital Asset Pricing Model*

---

## ⭐ If you found this project useful, consider giving it a star!
