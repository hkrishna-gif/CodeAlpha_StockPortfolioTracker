# CodeAlpha Task 2 - Stock Portfolio Tracker

A Python program that allows users to track their stock portfolio, calculate total investment value, and save the report to a CSV file.

## Features
- Predefined stock prices for AAPL, TSLA, GOOGL, MSFT, AMZN
- User can enter stock symbol and quantity
- Validates stock symbol and quantity
- Calculates value for each stock
- Calculates total portfolio investment
- Saves portfolio report to `stock_portfolio.csv`
- Displays saved CSV using Pandas

## Stock Prices Used
- AAPL: $180
- TSLA: $250
- GOOGL: $140
- MSFT: $330
- AMZN: $130

## Technologies Used
- Python
- Dictionary
- Loops and Conditionals
- CSV File Handling
- Pandas

## How to Run
python codealpha_task2_stock_portfolio_tracker.py

## Sample Output
Enter stock symbol (or type 'done' to finish): AAPL
Enter quantity: 5
Enter stock symbol (or type 'done' to finish): TSLA
Enter quantity: 2
Enter stock symbol (or type 'done' to finish): GOOGL
Enter quantity: 3
Enter stock symbol (or type 'done' to finish): MSFT
Enter quantity: 4
Enter stock symbol (or type 'done' to finish): AMZN
Enter quantity: 1
Enter stock symbol (or type 'done' to finish): done

----- FINAL PORTFOLIO REPORT -----
AAPL | Qty: 5 | Price: $180 | Value: $900
TSLA | Qty: 2 | Price: $250 | Value: $500
GOOGL | Qty: 3 | Price: $140 | Value: $420
MSFT | Qty: 4 | Price: $330 | Value: $1320
AMZN | Qty: 1 | Price: $130 | Value: $130

Total Investment Value: $3610

Portfolio saved successfully to stock_portfolio.csv
