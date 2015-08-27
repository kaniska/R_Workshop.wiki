### Time Series Forecasting

Time series data are useful when you are forecasting something that is changing over time (e.g., stock prices, sales figures, profits, etc.). Examples of time series data include:

Daily IBM stock prices
Monthly rainfall
Quarterly sales results for Amazon
Annual Google profits

Ref : https://www.otexts.org/fpp/1/4

### Methods

1. explanatory model with predictor variables : 
ED=f(current temperature, strength of economy, population,time of day, day of week, error).
> explains why certain values being predicted
2. time series forecasting equation : EDt+1=f(EDt,EDt−1,EDt−2,EDt−3,…,error)
3. dynamic regression / mixed / linear system model : EDt+1=f(EDt,current temperature, time of day, day of week, error).

Why do we prefer time-series model ?
- it may be very difficult to measure the relationships between the features
- it is very difficult to forecast the various predictors in order to be able to forecast the variable of interest
- we are often more interested in knowing what will happen, not to know why it happens

### Case Study

Load sample US Electricity data :  library(expsmooth)

Plot the Quarterly data :  plot(usnetelec, type="l", main="Figure 1.1 Annual US net electricity generation"); 

Linear Regression for time series : fit1.1=tslm(usnetelec~trend);
** here we consider trend .. otherwise mean value will be used by the function
Linear Regression fits a straight line through the set of data points : Yt = A + Bt + e
** e => deviation of original data from the fitted line

Its important to have some idea on 