
# S&P 500 Volatility Forecasting Using GARCH

## Project Overview

This project analyzes volatility in S&P 500 daily returns and develops GARCH models to forecast short-term market volatility. Both Normal and Student-t GARCH(1,1) models are evaluated, with the Student-t model selected as the final model based on AIC and BIC.

## Key Steps

- Downloaded historical S&P 500 market data using Yahoo Finance
- Calculated daily percentage returns and squared returns
- Examined volatility clustering
- Tested for ARCH effects using the ARCH-LM test
- Fitted Normal GARCH(1,1) and Student-t GARCH(1,1) models
- Compared models using AIC and BIC
- Analyzed conditional volatility
- Performed residual diagnostics using ARCH-LM and Ljung-Box tests
- Generated a 5-day volatility forecast

## Final Model

The Student-t GARCH(1,1) model was selected because it produced lower AIC and BIC values than the Normal GARCH model and better accommodates the heavy-tailed behavior commonly observed in financial returns.

## Tools and Libraries

Python, Pandas, NumPy, Matplotlib, yfinance, statsmodels, and arch.

## Kaggle Notebook

The complete analysis is also available on Kaggle:

https://www.kaggle.com/code/bolaalonge/s-p-500-volatility-forecasting-using-garch
