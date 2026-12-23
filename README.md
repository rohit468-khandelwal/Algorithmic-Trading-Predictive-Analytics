# Algorithmic-Trading-Predictive-Analytics
Algorithmic Trading and Predictive Analytics using Python and Nifty 50 historical data. Includes technical indicators, moving averages, trading signals, strategy returns, Buy &amp; Hold comparison, and risk analysis.

# Algorithmic Trading & Predictive Analytics

## Project Overview
This project focuses on algorithmic trading and predictive analytics using historical Nifty 50 stock market data downloaded from Yahoo Finance.

The project uses Python to analyze market trends, generate trading signals, and evaluate the performance of a Moving Average Crossover trading strategy.

## Dataset
- **Source:** Yahoo Finance
- **Asset:** Nifty 50 (^NSEI)
- **Duration:** Last 3 years
- **Frequency:** Daily historical data

### Selected Columns
- Date
- Open
- High
- Low
- Close
- Volume

## Question 1: Data Collection & Preparation

- Download daily historical Nifty 50 data using yfinance.
- Retain the required OHLCV columns.
- Handle missing values.
- Plot the daily closing price over time.

## Question 2: Feature Engineering

Create the following technical indicators:

1. **5-Day Moving Average:** Average closing price over 5 trading days.
2. **20-Day Moving Average:** Average closing price over 20 trading days.
3. **Daily Return (%):** Percentage change in daily closing prices.
4. **Volatility:** 20-day rolling standard deviation of daily returns.
5. **Volume Change (%):** Percentage change in daily trading volume.

Display the first 10 rows of the updated dataset.

## Question 3: Trading Strategy

Implement a Moving Average Crossover strategy.

- **Buy Signal (1):** 5-day MA crosses above 20-day MA.
- **Sell Signal (-1):** 5-day MA crosses below 20-day MA.
- **Hold Signal (0):** No crossover occurs.

A new column named `Signal` is created to identify trading decisions.

## Question 4: Strategy Performance Evaluation

Calculate and compare:

- Moving Average Crossover strategy returns.
- Buy & Hold strategy returns.
- Total Return.
- Maximum Drawdown (approximate).

Plot both equity curves to compare the performance of the strategies.

## Technologies & Libraries Used

- Python
- Google Colab
- Yahoo Finance (yfinance)
- Pandas
- NumPy
- Matplotlib

## Key Learning Outcomes

- Historical financial data collection.
- Financial data cleaning and preparation.
- Technical indicator calculation.
- Algorithmic trading signal generation.
- Moving Average Crossover strategy implementation.
- Investment performance and risk analysis.

## Conclusion

This practical demonstrates how historical market data and technical indicators can be used to develop a basic algorithmic trading strategy and compare its performance against a traditional Buy & Hold approach.
