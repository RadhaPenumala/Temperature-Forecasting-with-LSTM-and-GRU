# Temperature-Forecasting-with-LSTM-and-GRU

**Assignment 3**: Sequence Modelling with RNN, LSTM and GRU (30 marks)

**Problem statement**. A business wants to (A) detect whether a customer review is positive or negative, and (B) forecast the next day’s minimum temperature to plan its stock.

**Dataset**

daily_min_temperatures.csv: daily minimum temperatures in Melbourne, 1981–1990.

**Part B**: Temperature Forecasting (10 marks)

1. Use the previous 30 days to predict the next day. Train on 1981–1988 and test on 1989–1990, without shuffling before the split. (3 marks)

2. Train an LSTM or GRU, report MAE and RMSE, and plot actual against predicted values. (5 marks)

3. Compare with a baseline that predicts tomorrow’s temperature as equal to today’s. (2 marks)

**Written question** : What is the vanishing gradient problem, and how do LSTM and GRU reduce it?

**Target**: at least 70% test accuracy in Part A(Sentiment Analysis), and a lower MAE than the baseline in Part B (Temperature Forecasting).
