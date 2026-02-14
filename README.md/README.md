# Trader Performance vs Market Sentiment
## Round-0 Assignment – Primetrade.ai

### Overview

This project analyzes how Bitcoin market sentiment (Fear & Greed Index) influences trader behavior and performance on Hyperliquid.

The objective is to determine whether sentiment impacts:

- Trader profitability (PnL)
- Win rate consistency
- Trade frequency
- Position sizing behavior
- Directional bias (Long/Short)
- Volatility exposure

The analysis also includes a predictive modeling component to evaluate whether sentiment and trading behavior can forecast profitable trading days.

---

## Datasets Used

1. Bitcoin Market Sentiment Dataset  
   - Date  
   - Sentiment Classification (Fear, Greed, Extreme Fear, Extreme Greed, Neutral)

2. Hyperliquid Historical Trader Data  
   - Account  
   - Coin  
   - Execution Price  
   - Size (USD & Tokens)  
   - Side (Buy/Sell)  
   - Closed PnL  
   - Fee  
   - Timestamp  

---

## Methodology

### 1. Data Preparation
- Converted timestamps to daily level
- Aligned trader data with sentiment dataset
- Checked for missing values and data consistency

### 2. Feature Engineering
- Daily aggregated PnL
- Daily trading volume
- Trade frequency per day
- Average trade size (USD)
- Win rate per sentiment regime
- Long/Short ratio
- Volatility proxy using absolute daily PnL

### 3. Sentiment vs Performance Analysis
Compared:
- Profitability across Fear vs Greed regimes
- Win rate differences
- Volatility concentration

### 4. Behavioral Analysis
Examined whether traders change behavior during different sentiment phases:
- Trade frequency spikes during Fear
- Position sizing shifts between regimes
- Directional bias changes

### 5. Predictive Modeling (Bonus)
A Random Forest classifier was trained to predict whether a trading day would be profitable using:
- Sentiment value
- Trading volume
- Fees
- Execution metrics

Feature importance analysis was used to evaluate predictive drivers.

---

## Key Insights

- Trader profitability is significantly higher during Fear and Extreme Fear periods.
- Extreme Greed shows higher win rates but smaller average profit magnitude.
- Trade frequency increases sharply during Fear regimes, indicating panic-driven participation.
- Average trade sizes are smaller during Fear and larger during Greed, suggesting behavioral risk shifts.
- Trading activity intensity is a stronger profitability driver than sentiment value alone.
- Sentiment acts primarily as a volatility amplifier rather than a directional predictor.

---

## Strategy Recommendations

1. Increase controlled exposure during Fear regimes where volatility-driven opportunities are higher.
2. Reduce position concentration during Greed phases to manage overconfidence risk.
3. Use sentiment as a volatility signal rather than a pure direction indicator.
4. Adjust trade frequency dynamically based on market regime.

---

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib / Seaborn
- Scikit-learn

---

## How to Run

1. Install required libraries:

   pip install pandas numpy matplotlib seaborn scikit-learn

2. Open the notebook:

   notebook/SentimentEdge_Analysis.ipynb

3. Run all cells sequentially.
