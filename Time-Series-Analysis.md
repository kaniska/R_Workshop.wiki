### Time Series Forecasting

Time series data are useful when you are forecasting something that is changing over time (e.g., stock prices, sales figures, profits, etc.). Examples of time series data include:

Daily IBM stock prices
Monthly rainfall
Quarterly sales results for Amazon
Annual Google profits

Ref : https://www.otexts.org/fpp/1/4

Forecasting is estimating how the sequence of observations will continue
into the future  ( http://robjhyndman.com/uwafiles/fpp-notes.pdf )

### Basic concepts

1. explanatory model with predictor variables : 
ED=f(current temperature, strength of economy, population,time of day, day of week, error).
> explains why certain values being predicted
2. time series forecasting equation : EDt+1=f(EDt,EDt−1,EDt−2,EDt−3,…,error)
3. dynamic regression / mixed / linear system model : EDt+1=f(EDt,current temperature, time of day, day of week, error).

Why do we prefer time-series model ?
- it may be very difficult to measure the relationships between the features
- it is very difficult to forecast the various predictors in order to be able to forecast the variable of interest
- we are often more interested in knowing what will happen, not to know why it happens

Ref : http://robjhyndman.com/hyndsight/forecasting/


### Software

install.packages("fpp", dependencies=TRUE)
forecast package (for forecasting functions)
• tseries package (for a few time series functions)
• fma package (for lots of time series data)
• expsmooth package (for more time series data)
• lmtest package (for some regression functions)

### Demo : 
Ref : http://robjhyndman.com/uwafiles/fpp-notes.pdf

#### Simple Forecasting : Analyze sample US Electricity data :  
library(expsmooth)
Plot the Quarterly data :  plot(usnetelec, type="l", main="Annual US net electricity generation"); 

Linear Regression for time series : fit1.1=tslm(usnetelec~trend);
** here we consider trend .. otherwise mean value will be used by the function
Linear Regression fits a straight line through the set of data points : Yt = A + Bt + e
** e => deviation of original data from the fitted line

check coef(fit1.1) to find intercept and trend (negative / positive )

this estimated coeff can be now used in linear regression to predict a new value : yˆt = βˆ1 + βˆ2t

how good is this coeff ?  goodness of fit -> R(sq) = 1- Sum(y^t(sq)) / Su(yt(sq))

summary(fit1.1)$r.squared -> 0.99   => a linear fit explains 99% of variations => Very Good !

so now we are ready to forecast with 90% confidence band - 
plot(forecast(fit1.1,level=90));

if R(sq) is low , definitely there is noise in data and we should verify the residuals of the fit : 
plot(resid(fit1.2),xlab=NULL,main="Residuals of Stocks data")

If residuals are not independent i.e. error depends on other factors , we need stochastic models to consider residuals.

Next we consider RMSE as another 'fitness measure' : 
|
RMSE<-function(x,y=NULL){
if (is.null(y)){
rmse=sqrt(mean(x^2))
} else {
rmse=sqrt(mean((x-y)^2))
}
return(rmse);
}
insample.rmse1.1=RMSE(fit1.1$residuals);
|
point to be noted , above rmse is calculated on data already seen

#### Self-Regression and out-sample Error calculation

We need to actually calculate of errors on future data points as well i.e. need to find out-sample Error .

if we see out-sample error is worse than in-sample error , we are then kinda sure that linear fit will provide better prediction .

> past=window(usnetelec,end=1995);
> fit1.1.a=Arima(past,include.drift=TRUE);
> future=window(usnetelec,start=1995)[seq(1+1,1+5)];
> outsample.rmse1.1=RMSE(forecast(fit1.1.a,h=5)$mean,future);
[1] "Out-Sample rmse: 150.55"

Repeat multiple times .

Note that if data fitted in N terms (cubic, quadratic) in-sample error will eventually go down !

#### Choosing a proper Error Measure

RMSE may be dominated by a few large differences and may not give the entire picture.
In applications where the time series, and hence the forecasts, are prone to wild swings, a more robust measure
of error is the mean absolute error which is defined as
MAD = Mean(|yt − yˆt|) 
for sudden bursts of high peaks and sudden low hits consider Median(|yt − yˆt|) 

In weather forecasting, for example, RMSE or MAD are the preferred error metrics because they stress more
on extreme events. 

In retail or e-commerce, one generally goes with percentage variants of the mean or
median absolute errors, also popularly referred to as the MAPE (or mean/median absolute percentage error),

MAPE = Mean(|yt − yˆt| / yt)× 100 , Median APE very good measure for Demand Forecasting 

Yt = Q0 + QYt-1 + et
>> intercept depends on last time point …. 

So start with a simple model and make it better n better …..
find if current time val depends on entire history ? 
or only on immediate past ?  or only on last 2 past periods ?

#### Linear Regression as a function of multiple variables

if we plot following data , we find that cardiovascular mortality  is related to temperature and pollutants.

library(lattice); #Used for plotting data in data.frame
load("la_pollution.Rdata");
xyplot(tempr+part+cmort~week, data=lapol, type="l", main="LA pollution data",
auto.key=list(columns=3));
print(str(lapol));

#### Cross-validation on time-series data
http://robjhyndman.com/hyndsight/tscvexample/
http://robjhyndman.com/talks/RevolutionR/12-Cross-validation.pdf
Todo :  hands-on coding ....

#### ARIMA Models

example("forecast.ar")

| frcst.> fit <- Arima(WWWusage,c(3,1,0))
| frcst.> plot(forecast(fit))

Forecast from Arima(0,3,1)
frcst.> library(fracdiff)
frcst.> x <- fracdiff.sim( 100, ma=-.4, d=.3)$series
frcst.> fit <- arfima(x)
frcst.> plot(forecast(fit,h=30))

Forecast from Arima(0,0.15,1) . shows further improvement

#### Complex seasonality : 

Forecasts from BATS(1, {0.0}, 0.94, -)
> fit <- tbats(dowjones)
> fcast <- forecast(fit)
> plot(fcast)

Ref : http://robjhyndman.com/uwafiles/fpp-notes.pdf
