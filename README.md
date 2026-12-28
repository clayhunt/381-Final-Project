# SPY Volatility Prediction Using Machine Learning

This repository contains a CMSE 381 final project studying whether recent market and individual-stock volatility can help predict SPY's realized volatility over the next five trading days.

## Main project notebook

**[SPY Volatility Prediction](SPY_Volatility_Prediction.ipynb)** is the primary notebook. It contains the data exploration, feature construction, time-ordered training/testing workflow, regression modeling, and evaluation.

## Supporting files

- `Classifcation.ipynb` — earlier exploration and classification-related work.
- `Strategy_backtest (2).ipynb` — separate exploratory strategy backtest notebook; it is not the main volatility-prediction analysis.
- `ProjectTemplate.ipynb` — original CMSE 381 report template.
- `stock_data.csv` — stock dataset used by the project.
- `Cell 34.csv` — supplementary exported data.
- The two PDF files contain the course project template and assignment description.

## Project overview

The main analysis uses historical prices for SPY, the VIX, and 14 individual companies. It constructs rolling volatility features and predicts future five-trading-day SPY volatility. The notebook compares regression approaches, including multiple linear regression and LASSO, using a chronological train/test split to respect the time order of financial data.

## Running the notebook

Open `SPY_Volatility_Prediction.ipynb` in Jupyter Notebook, JupyterLab, or Google Colab and run the cells in order. The notebook retrieves historical market data using Yahoo Finance data tools; results may depend on data-provider availability and the date the notebook is run.

## Course context

Michigan State University — CMSE 381, Fall 2026.
