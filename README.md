# Investment Strategy Simulator
## Project Authors

- Matthew Gorth
- Chase Cohen

University of Miami | BTE 320 | Fall 2026
## Project Overview

The Investment Strategy Simulator is a Python-based application that analyzes historical investment performance and compares the risk and returns of different portfolio strategies using 20 years of S&P 500 and 10-year U.S. Treasury bond return data from 2006 to 2025.

This project was developed as a pair-programming final project at the University of Miami.

## Features

- User-defined initial investment amount
- Custom stock and bond portfolio allocations
- Adjustable historical investment period
- Comparison of four investment strategies
- Historical portfolio growth simulations
- Investment performance and risk analysis
- Data visualization
- Downloadable CSV performance reports

## Investment Strategies

| Investor Type | Stocks | Bonds |
|---|---:|---:|
| Conservative | 20% | 80% |
| Moderate | 60% | 40% |
| Aggressive | 90% | 10% |
| Custom | User-defined | User-defined |

## Performance Metrics

The application calculates:

- Final portfolio value
- Total profit or loss
- Total percentage return
- Annualized return
- Annual return volatility
- Best and worst annual returns
- Number of years with negative returns

## Programming Concepts

- Python
- Object-oriented programming (OOP)
- Classes, objects, and methods
- Lists and dictionaries
- Loops and conditional statements
- Exception handling
- Pandas DataFrames
- CSV importing and exporting
- Data visualization

## Dataset

The market_returns.csv file contains annual stock and Treasury bond returns from 2006 through 2025, expressed as decimals.

## How to Run

1. Open BTE_Final_Project.ipynb in Google Colab.
2. Download market_returns.csv from this repository.
3. Upload the CSV file into the Colab Files panel.
4. Run all notebook cells.
5. Enter an initial investment amount, desired stock allocation, starting year, and ending year.
6. Review the generated tables, graphs, and performance reports.

## Assumptions and Limitations

The simulation assumes annual portfolio rebalancing, reinvestment of returns, no additional contributions, and no taxes or transaction fees.

Historical performance does not guarantee future results. The application is designed for educational and analytical purposes rather than financial advice.

