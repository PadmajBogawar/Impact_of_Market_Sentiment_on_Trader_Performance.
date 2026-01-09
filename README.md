# Impact_of_Market_Sentiment_on_Trader_Performance.

## Overview
This project analyzes how **market sentiment (Fear vs Greed)** impacts trader behavior and performance using:
- Bitcoin Fear & Greed Index
- Historical trader data from Hyperliquid

The goal is to identify behavioral patterns that can support better trading and risk management decisions.

---

## Datasets
- **Fear & Greed Index**
  - Date
  - Classification (Fear / Greed)

- **Trader Data**
  - Execution price, size, side
  - Leverage, closedPnL
  - Timestamp, account, symbol

---

## Key Questions
- Do traders perform better during Fear or Greed?
- Does leverage usage change with sentiment?
- Are returns better after adjusting for risk?

---

## Methodology
1. Cleaned and merged datasets using trade date
2. Engineered risk-adjusted performance metrics
3. Analyzed performance, leverage, and position size by sentiment
4. Validated findings using statistical tests

---

## Key Findings
- Traders are more profitable during **Greed** periods
- Leverage usage increases during Greed
- Risk-adjusted returns are superior during Greed
- Fear leads to conservative behavior and weaker performance

---

## Tools Used
- Python
- Pandas
- NumPy
- Matplotlib
- SciPy

---

## Practical Takeaways
- Sentiment should be part of trading decision-making
- Risk controls can be dynamically adjusted using sentiment
- Platforms can improve trader safety using sentiment-based alerts

---

## Author
**Padmaj Bogawar**  
Data Scientist Internship Candidate
