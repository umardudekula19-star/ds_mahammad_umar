# Cryptocurrency Trading Analysis with Market Sentiment

## 📌 Project Overview
This project analyzes historical cryptocurrency trading data alongside the **Fear & Greed Index** to understand how market sentiment influences trading behavior, profitability, and risk-taking. The study aggregates daily trading metrics and examines trends in profitability, trading volume, leverage, and trade frequency under different market sentiments.

---

## 📂 Project Structure

ds_mahammad_umar/
├── notebook_1.ipynb # Main Jupyter Notebook with full analysis
├── csv_files/ # Folder containing input CSV datasets
│ └── *historical_data.csv
| └── *fear_greed_index.csv
├── outputs/ # Folder containing saved plots and figures
│ └── *.png / *.jpg
├── ds_report.pdf # Final project report with insights and visualizations
└── README.md # This file

---

## 🗂 Datasets
1. **historical_data.csv**: Contains trade-level details such as timestamp, coin, trade size, execution price, PnL, and trade direction.
2. **fear_greed_index.csv**: Contains daily Fear & Greed Index data with sentiment classification.

---

## 🛠 Methodology
1. **Data Cleaning & Preprocessing**
   - Fixed missing timestamp minutes and converted dates to `datetime`.
   - Simplified trade directions to `Buy/Long`, `Sell/Short`, and `Other`.
   - Estimated leverage as `Size USD / Execution Price`.

2. **Aggregation**
   - Calculated daily metrics: 
     - Total PnL (`Closed PnL`)  
     - Total trade volume (`Size USD`)  
     - Average estimated leverage (`Estimated_Leverage`)  

3. **Sentiment Integration**
   - Merged daily trading metrics with Fear & Greed Index.
   - Filtered rows with missing sentiment values.

4. **Analysis & Visualization**
   - Average metrics by sentiment (Fear vs Greed)
   - Trade frequency vs sentiment
   - Time series plot of daily volume and PnL with sentiment background

---

## 📊 Key Insights
- Traders earned **higher profits during Fear periods**.
- **Trading volume** was higher during Fear sentiment.
- Traders took **more risk (higher leverage)** during Greed periods.
- **Market sentiment significantly influences trading activity and profitability.**

---

## 🖼 Visualizations
- **Average Profitability by Sentiment**: `outputs/fig_pnl_by_sentiment.png`  
- **Average Daily Trade Volume by Sentiment**: `outputs/fig_trade_volume_by_sentiment.png`  
- **Average Estimated Leverage by Sentiment**: `outputs/fig_leverage_by_sentiment.png`  
- **Trade Frequency by Sentiment**: `outputs/fig_trade_frequency_by_sentiment.png`  
- **Daily Volume & Avg PnL vs Market Sentiment**: `outputs/sentiment_vs_volume_pnl.png`  

---

## 📁 How to Run
1. Clone this repository:
   git clone https://github.com/umardudekula19-star/ds_mahammad_umar.git

Install dependencies:

pip install pandas matplotlib numpy
Open notebook_1.ipynb in Jupyter Notebook or Google Colab and run all cells sequentially.

📝 Author
Name: D. Mahammad Umar
Email: umardudekula19@.com
GitHub: https://github.com/umardudekula19-star







