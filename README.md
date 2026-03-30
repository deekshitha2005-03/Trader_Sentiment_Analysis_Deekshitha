# 📊 Trader Behavior vs Market Sentiment Analysis

## 📌 Overview
This project analyzes how trader performance and behavior change under different market sentiment conditions using trading data and the Fear & Greed Index.

The goal is to understand:
- How sentiment impacts profitability
- How trader behavior changes (leverage, trade size, frequency)
- What strategies can be derived from these patterns

---

## 📂 Dataset
The project uses two datasets:

1. **Historical Trading Data**
   - Account, trade size, PnL, leverage-related fields
   - Timestamp of each trade

2. **Fear & Greed Index**
   - Daily market sentiment classification:
     - Fear
     - Greed
     - Extreme Greed
     - Neutral

---

## ⚙️ Data Preparation
- Converted timestamps to datetime format
- Aggregated data at daily level
- Merged trading data with sentiment data
- Created key metrics:
  - Daily PnL
  - Win rate
  - Trade frequency
  - Leverage (proxy)
  - Long/Short ratio

---

## 📊 Analysis

### 🔍 Key Questions Answered:
- Does trader performance vary across Fear vs Greed markets?
- Do traders change behavior based on sentiment?
- Which trader segments perform better?

---

## 📈 Key Insights

1. **Higher profitability during Greed phases**
   - Greed markets show the highest average PnL (~87.9)
   - Indicates strong trend-following opportunities

2. **Fear markets show lower win rate but decent profits**
   - Win rate drops (~41.5%)
   - Suggests high-risk, high-reward trades

3. **Extreme Greed leads to excessive leverage**
   - Very high leverage (~2078)
   - Lower returns compared to normal Greed
   - Indicates overconfidence and inefficient risk-taking

---

## 📉 Behavioral Observations
- Highest trading activity during Fear → panic trading
- Larger position sizes during Extreme Greed
- Weakest performance during Neutral markets

---

## 💡 Strategy Recommendations

### 🚀 Strategy 1: Controlled Aggression (Greed Markets)
- Increase trading activity
- Limit leverage exposure

### 🚀 Strategy 2: Defensive Trading (Fear Markets)
- Reduce leverage
- Focus on high-confidence trades only

---

## 🤖 Bonus: Predictive Model
A simple Random Forest model was used to predict trade profitability using:
- Leverage
- Trade size

---

## 🛠️ Tech Stack
- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

---

