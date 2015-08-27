Forecasting & Applied Time Series Analysis in R
Shubhankar Ray
June 18, 2015
Contents
Chapter 1. Linear Regression 4
1.1 Linear Regression . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 5
1.2 In-sample vs Out-sample Errors . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 8
1.3 Error-metrics . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 9
1.4 Linear regression on other covariates . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 9
Chapter 2. AR models 12
2.1 AR(p) models . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 13
2.1.1 AR(1) model . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 13
2.1.2 AR(2) model . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 14
2.2 Model Selection and Over-fitting . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 15
2.3 Non-stationarities . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 16
Chapter 3. Simple Moving Averages and Exponential Smoothing 19
3.1 Simple Moving Average . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 19
3.2 Simple Exponential Smoothing . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 21
3.3 SES for trend and seasonal non-stationary time series . . . . . . . . . . . . . . . . . . . . . . . 23
Chapter 4. ARMA and MA models 24
4.1 ARMA(p, q) models . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 24
4.2 Stationarity of ARMA processes . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 26
Chapter 5. Static Trend and Seasonal Patterns 28
5.1 ARMA models with trend and seasonal non-stationarities . . . . . . . . . . . . . . . . . . . . . 28
5.2 Variance Stabilizing Transforms . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 30
5.3 Time series with multiple static seasonal patterns . . . . . . . . . . . . . . . . . . . . . . . . . . 34
Chapter 6. ARIMA models 35
6.1 ARIMA(p, d, q) models . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 35
6.2 Diagnostics for Unit Roots . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 37
6.3 Relationship to Simple Exponential Smoothing . . . . . . . . . . . . . . . . . . . . . . . . . . . 40
1
Chapter 7. Time-varying seasonality & SARIMA models 41
7.1 Seasonal or SARIMA(p, d, q)(P, D, Q) models . . . . . . . . . . . . . . . . . . . . . . . . . . . . 43
7.2 Short-term vs Long-term forecasting . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 43
7.3 Time-varing trend and multiple seasonal patterns . . . . . . . . . . . . . . . . . . . . . . . . . . 45
Chapter 8. Dynamic Linear Models 46
8.1 Local level model . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 46
8.2 Relationship to ARIMA models . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 46
8.3 Local linear model . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 46
8.4 Seasonal Models . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 47
8.5 Forecasting with DLMs . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 48
8.6 Multivariate DLMs and missing data . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 48
2
This tutorial is intended to be a practical guide to forecasting and time series analysis. The problems
faced by forecasters can be best understood by looking at example time series datasets. To this end I have
used example datasets throughout this tutorial to motivate the techniques or models commonly used by
practitioners. Moreover, the example datasets that were selected from popular texts in time series analysis.
Time series data consists of a sequence of observations over time. Everyday examples include hourly stock
prices, daily peak temperatures, monthly employment indices, annual crop yields, etc. We generally assume
the observations to be equally spaced in time; and this goes well with the fact that most economic and
business time series are measured at equally spaced intervals.
Forecasting involves looking at the past and predicting the future. Examples include the forecasting demand
of individual items at Walmart.com which allows the planners and merchants to make better decisions around
inventory management; or the forecasting of employment indices which tells economists about the overall
direction in which the economy is moving.
All forecasting starts by visualization of the time series and making a note of the temporal patterns which
can then be introduced as components-into or properties-of a statistical model. The statistical model is then
fitted to the historical time-series following which some goodness-of-fit measures can be examined or the
modeler may simply plot the fit against the historical time series to see how well it replicates the temporal
patterns. This process is very iterative as the modeler tinkers around with several candidate models and tries
to refine those which seem to better explain the historical time series.
In this tutorial I have tried to stress on this iterative model building process. Also I have tried to motivate
the forecasting methods from basic statistical principles (even the seemingly ad hoc ones), while trying to
avoid the mathematical underpinnings of time series analysis wherever possible. This I hope will help the
reader to see the complex models as natural and systematic extensions to the simpler models introduced in
earlier chapters.
The first chapter very briefly visits linear regression applied to a simple time series. In subsequent chapters, I
build up the complexity of the time series datasets and the modeling techniques in slow progression. The last
chapter talks about forecasting of panel time series of item sales at Walmart.com and the Bayesian forecasting
methods used by the SIMS forecasting team.
All the forecasting or time series analysis techniques discussed in this tutorial are available in many statistical
platforms such as SAS, IBM SPSS and R. Here I will use R primarily because it is open source and also
because it is more programmable than any of the other platforms. You can install R on your computer by
going to r-project.org and by following the instructions for the specific operating system. In R you can install
any package by typing install.packages(“packagename”). If that doesn’t work, go to r-project.org to learn
how to install contributed packages.
Please leave any comments, suggestions or questions you might have. This will greatly help me to improve
the content or the style of presentation in this tutorial. Let me know if you would like me to cover any specific
topics or if you think you have an interesting time series analyzing which will be useful to anyone reading
this tutorial.
3
Chapter 1. Linear Regression
by Shubhankar Ray, SIMS Forecasting
We start the tutorial with simple linear regression which is probably the simplest time series model; however,
when used correctly it can be a very effective tool in the modeler’s toolbox. A good understanding of linear
regression or linear models is particularly useful because many popular time series models are linear (in
fact all the models covered in this tutorial are linear), which means that they can be cast into a linear
regression-like form.
US net electricity generation data Figure 1.1 shows 55 observations of annual US net electricity generation
(in billion kwh) from 1949 through 2003. This data is taken from the text “Forecasting with Exponential
Smoothing” by Hyndman et al. which comes with a R package called “expsmooth” that can be downloaded
by typing install.packages(“expsmooth”) in R. This dataset is stored as a time series (ts) object in R that is
available for plotting and analysis once the package is loaded,
options(warn=-1); #turning off unnecessary warning messages for this tutorial
suppressMessages(library(expsmooth)); #suppressing unneeded messages while loading library
plot(usnetelec, type="l", main="Fig 1.1 Annual US net electricity generation");
Fig 1.1 Annual US net electricity generation
Time
usnetelec
1950 1960 1970 1980 1990 2000
500 1500 2500 3500
str(usnetelec);
## Time-Series [1:55] from 1949 to 2003: 296 334 375 404 447 ...
The plot(. . . ) function shows the quarterly time series. Note that R is able to automatically figure out the
tick locations on the X-axis from the encoded time information in the ts object. The ts object’s details can
be extracted by the function str(. . . ). The ts object is used only for programming convenience and it is by no
means the only way to do TSA in R. The ts object allows the beginner to use many simple TSA functions in
R that were designed to work with ts objects.
Walmart Brazil Ratio of Authorized to Captured Sales Figure 1.2 shows 217 observations of weekly
ratio of authorized vs captured sales at www.walmart.com.br from 2010 through 2014. This data is stored as
4
ts object in the br_auth_sales.Rdata file (Rdata is a compressed file format used for storing datasets in R)
and can be loaded by using the load(. . . ) function,
load("br_auth_sales.Rdata");
plot(br_auth_sales, type="l", main="Fig 1.2 Weekly authorized/captured walmart.com.br sales ratios");
Fig 1.2 Weekly authorized/captured walmart.com.br sales ratios
Time
br_auth_sales
2010 2011 2012 2013 2014
0.82 0.86 0.90
str(br_auth_sales);
## Time-Series [1:217] from 2010 to 2014: 0.914 0.921 0.924 0.914 0.915 ...
1.1 Linear Regression
We fit a straight line through the data to see how it looks,
yt = β1 + β2t + t, t = 1, . . . , N
where β1 and β2 are the intercept and slope; and t are the independent errors representing the deviations of
the time series from the fitted line. In linear regression the errors t represent the deviation from the fitted
line or the variation that cannot be accounted for.
Linear regression for usnetelec data can be performed using the tslm(. . . ) function in the forecast package,
where 1 stands for the intercept and time(usnetelec) stands for the slope,
library(forecast);
fit1.1=tslm(usnetelec~trend);
coef(fit1.1);
## (Intercept) trend
## 5.575758 70.231580
5
summary(fit1.1)$r.squared
## [1] 0.9920403
The function coef(. . . ) returns the estimated coefficients, which can now be plugged into the linear regression
for any t to generate the forecasts,
yˆt = βˆ
1 + βˆ
2t
To quantify the goodness of this fit, we look at the R-square,
R
2 = 1 −
PN
i=1 yˆ
2
t PN
i=1 y
2
t
by using the summary(. . . ) function. The R2 which happens to be 0.99. In other words, a linear fit explains
99% of the total variation. Forecasting by simple linear regression seems to suffice in this case. We can also
plot the forecasts along with the 90% confidence bands,
plot(forecast(fit1.1,level=90),
main="Fig 1.3 Forecasts for US net electricity generation ");
Fig 1.3 Forecasts for US net electricity generation
1950 1960 1970 1980 1990 2000 2010
1000 3000
Apply linear regression to the walmart.com.br dataset,
library(forecast);
fit1.2=tslm(br_auth_sales~trend);
coef(fit1.2);
## (Intercept) trend
## 0.9157958810 -0.0002631575
summary(fit1.2)$r.squared
## [1] 0.6335819
6
leads to a R2 of 0.63, which means that we have managed to capture only 63% of the total variation. This
was probably also to be expected from the higher noise levels in the dataset as evident in Figure 1.2. Again
we can plot the forecasts for the walmart.com.br dataset,
plot(forecast(fit1.2,level=90),
main="Fig 1.4 Forecasts for ratio of auth/captured walmart.com.br sales");
Fig 1.4 Forecasts for ratio of auth/captured walmart.com.br sales
2010 2011 2012 2013 2014
0.82 0.86 0.90
In linear regression we generally assume the errors t to be independent. It is important to verify that this
assumption is true by looking at the residuals of the fit particularly when the model’s R2
is small,
plot(resid(fit1.2),xlab=NULL,
main="Fig 1.5 Residuals of auth/captured walmart.com.br sales ratios");
Fig 1.5 Residuals of auth/captured walmart.com.br sales ratios
resid(fit1.2)
2010 2011 2012 2013 2014
−0.06 −0.02 0.02
The plot suggests clearly that there is residual structure in the residuals. When the residuals are not
independent or are correlated, then it might be possible to model some of the residual structure using
stochastic processes. We will revisit this dataset in later chapters to see whether modeling the residual
structure can lead to better forecasts.
7
1.2 In-sample vs Out-sample Errors
In addition to the R2 we can also look at the in-sample mean square error (RMSE), which is given by
RMSE =
vuut
1
N
X
N
t=1
(yt − yˆt)
2,
where {yt} is the data and {yˆt} is the model fit during the same period. Note that the in-sample RMSE
looks at the difference between the original and fitted time series; and thereby measures the goodness-of-fit of
the model on all the data the model has already seen.
We can calculate this for the usnetelec dataset as follows,
RMSE<-function(x,y=NULL){
if (is.null(y)){
rmse=sqrt(mean(x^2))
} else {
rmse=sqrt(mean((x-y)^2))
}
return(rmse);
}
insample.rmse1.1=RMSE(fit1.1$residuals);
print(paste("In-Sample RMSE:",round(insample.rmse1.1,2)));
## [1] "In-Sample RMSE: 99.87"
Any model has an advantage when it comes to reproducing a piece of data it has already seen. For this reason,
a model with small in-sample RMSE may not necessarily forecast well in the future. Objective assessment of
the forecasting accuracy therefore requires the calculation of errors on future data points (not seen by the
model), which leads us to out-sample RMSE.
This can also be seen by calculating the out-sample RMSE. For out-sample RMSE we will make use of the
Arima(. . . ) function (with include.drift=TRUE, specifying trend) which provides functionality to make these
calculations easier. The Arima(. . . ) function will be used extensively in later chapters for modeling time
series.
#Do not fit the entire data, i.e. data<=1997
past=window(usnetelec,end=1997);
fit1.1.a=Arima(past,include.drift=TRUE);
#Assess the accuracy on future data, i.e. data>1997
future=window(usnetelec,start=1997)[seq(1+1,1+5)];
outsample.rmse1.1=RMSE(forecast(fit1.1.a,h=5)$mean,future);
print(paste("Out-Sample rmse:",round(outsample.rmse1.1,2)));
## [1] "Out-Sample rmse: 130.67"
The out-sample RMSE here is worse than the in-sample RMSE, which is generally the case. Also note
that the above calculation gives the forecast errors for a window of 5 years from 1998 through 2003. For a
more objective assessment, one can repeat the process on several time windows and take the average of the
out-sample rmses.
From these results, one might be inclined towards building more complex models to reduce the in-sample
errors & perhaps proportionally reduce the out-sample errors. In reality however, reducing the in-sample
8
errors beyond a certain point may actually hurt the forecast or out-sample errors. This is popularly referred
to as the problem of over-fitting that we will discuss in later sections. Over-fitting is a problem faced by
every time series modeler, we will cover this problem in more detail in the next chapter.
1.3 Error-metrics
In previous sections, we chose root mean-square error (RMSE) to assess the quality of forecasts. One of the
criticisms against RMSEs is that it takes the sum of the squares of the pointwise differences of the actual and
fitted time series and squaring can cause over-sensitivity to big differences. In other words, RMSE may be
dominated by a few large differences and may not give the entire picture.
In applications where the time series, and hence the forecasts, are prone to wild swings, a more robust measure
of error is the mean absolute error which is defined as
MAD =
1
N
X
N
t=1
|yt − yˆt|.
In some extreme cases, even the mean of absolute differences can be dominated by large values. For example,
in Walmart.com sales some items may sell a few hundred units per week for most of the year, but during the
holidays this number could climb up to several million. Here the MAD calculate over the entire year will be
dominated by the errors incurred or the differences during the holiday period! When such extreme events are
suspected, it may be helpful to a error measure which calculates the median of the sequence of differences
|yt − yˆt| rather than its mean.
Thus like the model(s) covered here on in the following chapter, the error measure is also something that the
modeler may have to well-define or at least look into for effective forecasting. Sometimes the choice of errors
can also depend on the area of application and can vary from industry to industry.
In weather forecasting, for example, RMSE or MAD are the preferred error metrics because they stress more
on extreme events. In retail or e-commerce, one generally goes with percentage variants of the mean or
median absolute errors, also popularly referred to as the MAPE (or mean/median absolute percentage error),
MAPE =
1
N
X
N
t=1
|yt − yˆt|
yt
× 100.
When robustness to large differences is desired one can replace the mean by the median. The median APE
also happens to be the measure used by us for demand forecasting at Walmart.com. MAPEs, like other error
measures, are not without problems - in particular, MAPEs takes more weight from the smaller values of the
time series, and this may not always make business sense.
1.4 Linear regression on other covariates
LA Pollution Study Figure 1.6 shows 508 average weekly of cardiovascular mortality, average weekly
temperatures and average particular levels in the Los Angeles County from 1970 through 1979. This data is
stored as data.frame object in the la_pollution.Rdata file. The data.frame object is R’s format for storing
tables with multiple columns. In fact, separate columns in this data.frame are available as separate ts datasets
in the R package called astsa which accompanies the popular graduate text “Time Series Analysis and Its
Applications” by Shumway and Stoffer.
library(lattice); #Used for plotting data in data.frame
load("la_pollution.Rdata");
xyplot(tempr+part+cmort~week, data=lapol, type="l", main="Figure 1.6 LA pollution data",
auto.key=list(columns=3));
9
Figure 1.6 LA pollution data
week
tempr + part + cmort
20
40
60
80
100
120
1970 1972 1974 1976 1978 1980
tempr part cmort
print(str(lapol));
## 'data.frame': 508 obs. of 4 variables:
## $ week : Date, format: "1970-01-01" "1970-01-08" ...
## $ cmort: num 97.8 104.6 94.4 98 95.8 ...
## $ tempr: num 72.4 67.2 62.9 72.5 74.2 ...
## $ part : num 72.7 49.6 55.7 55.2 66 ...
## NULL
There seems to be a relationship between cardiovascular mortality and the other covariates further confirmed
by plotting it versus the other covariates,
xyplot(cmort~tempr+part, data=lapol, type="p",
main="Figure 1.7 Cardiovascular mortality vs other covariates",
auto.key=list(columns=2));
10
Figure 1.7 Cardiovascular mortality vs other covariates
tempr + part
cmort
80
100
120
20 40 60 80 100
tempr part
Figure 1.7 makes these relationship clearer - cardiovascular mortality is related inversely to the temperature
and directly to the particular levels in the atmostphere. We can capture this relationship by linear regression,
fit1.3=lm(cmort~tempr+part,data=lapol);
coef(fit1.3);
## (Intercept) tempr part
## 110.5453149 -0.4782371 0.2882667
summary(fit1.3)$r.squared;
## [1] 0.3828304
The R2
is small compared to earlier examples, but it should still be possible to give projections about
cardiovascular mortality rates when the other two covariates are available.
11
Chapter 2. AR models
by Shubhankar Ray, SIMS Forecasting
Linear regression tries to explain the values of time series as a linear function of time or other covariates. In
practice, however, many time series may not have a trend or data may not come with additional explanatory
covariates. This brings us to auto-regressive models where one tries to explain the current values of the time
series by its own historical values!
Fish Recruitment Series Figure 2.1 shows monthly values of an fish recruitment series that reflects the
number of new fish surviving till a certain age. The size of fish populations can fluctuate by orders of
magnitude over time and recruitment time series are used to come up with environmental or agricultural
estimates, where the problem is to predict the number of fish larvae in one season that will surive and become
juvenile fish in the next season. The series is over a period of 453 months ranging over the years 1950 to
1987. This data is taken from the text “Time Series Analysis and Its Applications” by Shumway and Stoffer
which comes with a R package called “astsa”.
options(warn=-1);
suppressMessages(library(astsa));
plot(rec, type="l", main="Fig 2.1 Fish Recruitment");
Fig 2.1 Fish Recruitment
Time
rec
1950 1960 1970 1980
0 20 40 60 80 100
str(rec);
## Time-Series [1:453] from 1950 to 1988: 68.6 68.6 68.6 68.6 68.6 ...
The Recruitment series also shows several kinds of oscillations, a faster frequency that seems to repeat about
every 12 months and a slower frequency that seems to repeat about every 50 months.
12
2.1 AR(p) models
The observed fluctuations or variability in recruitment is characteristic common to many time series and
this example also shows why we need tools beyond linear regression. A more natural starting point for a
forecasting model is to use the past values of a time series to forecast the future.
An auto-regression is a regression where we try to explain Yt by its own lagged values,
Yt = φ0 + φ1Yt−1 + φ2Yt−2 + . . . + φpYt−p + t
The number of lagged terms p is called the order of auto-regression. The first-order auto-regression or AR(1)
is the simplest such model, where Yt is regressed on Yt−1.
2.1.1 AR(1) model
The AR(1) model is given by
Yt = φ0 + φ1Yt−1 + t
where φ0 is the intercept similar to the intercept in linear regression and φ1 is the AR(1) coefficient. If φ1 = 0,
then Yt−1 is not useful for forecasting Yt for all t. We also assume that the unexplained residuals or the
errors are independent, i.e. present values of t do not depend on t−1, t−2, . . .. This model still falls under
the general structure of linear regression and the same machinery of ordinary linear regression (OLS) can be
used to estimate the coefficients.
To fit AR models, we will use the Arima(. . . ) function from the forecast package in R,
suppressMessages(library(forecast));
fit2.1=Arima(rec,order=c(1,0,0));
print(coef(fit2.1));
## ar1 intercept
## 0.924856 61.253142
plot(forecast(fit2.1,level=90),
main="Fig 2.1 AR(1) Forecasts for Recruitment");
Fig 2.1 AR(1) Forecasts for Recruitment
1950 1960 1970 1980 1990
0 20 40 60 80 100
13
The forecasting accuracy of the AR(1) model can be assessed via the out-sample rmse. This time, however,
we will calculate the it by fitting the model over different time windows and look at the average out-sample
RMSE to get a more objective estimate of our model performance. More specifically, we will fit the model
ten times for years 1963, 1965, 1967, . . . , 1981 and average the out-sample RMSEs for 6 step-ahead or 6
month forecasts from each of these cases.
RMSE<-function(x,y=NULL){
if (is.null(y)){
rmse=sqrt(mean(x^2))
} else {
rmse=sqrt(mean((x-y)^2))
}
return(rmse);
}
out.sample.mses2.1=NULL;
for (year in seq(1963,1981,by=2)) {
past=window(rec,end=year);
future=window(rec,start=year)[seq(1+1,1+6)];
fit=Arima(past,order=c(1,0,0));
out.sample.mses2.1=c(out.sample.mses2.1,RMSE(forecast(fit,6)$mean,future));
}
out.sample.mse2.1=mean(out.sample.mses2.1);
print(paste("Avg. Out-Sample RMSE:",round(out.sample.mse2.1,2)));
## [1] "Avg. Out-Sample RMSE: 24.3"
2.1.2 AR(2) model
The obvious question at this point is whether there is a better AR model which could have led to smaller
out-sample mses. For example, what would have happened if we had regressed on two-lagged values or
alternatively used the AR(2) model which is given by
Yt = φ0 + φ1Yt−1 + φ2Yt−2 + t
This is easy to check by setting the order argument to (2,0,0), but first we will write a R function for average
out-sample RMSE calculation for any AR model.
ar.os.rmse<-function(p,h=6) {
osr=NULL;
for (year in seq(1963,1981,by=2)) {
past=window(rec,end=year);
future=window(rec,start=year)[seq(1+1,1+h)];
fit=Arima(past,order=c(p,0,0));
osr=c(osr,RMSE(forecast(fit,h)$mean,future));
}
osr=mean(osr);
return(osr);
}
We will now call this function with p = 2,
14
out.sample.mse2.2=ar.os.rmse(p=2);
print(paste("Avg. Out-Sample RMSE:",round(out.sample.mse2.2,2)));
## [1] "Avg. Out-Sample RMSE: 22.8"
The AR(2) model does seem to do better than the AR(1) model. It is also interesting to look at the coefficients
of the AR(2) model,
fit2.2=Arima(rec,order=c(2,0,0));
print(coef(fit2.2));
## ar1 ar2 intercept
## 1.3512196 -0.4612128 61.8584678
Note that |φ2| < |φ1| - this is typical of most time series where the dependence decays with the lag. This
dependence of time series on its past is referred to as its memory and memory is generally decaying in a
time series’ own lagged values. In plain words, most time series remember more about their recent (than to
distant) past.
2.2 Model Selection and Over-fitting
We saw earlier that the AR(2) performs better than a AR(1) model. The next question is whether there is a
better AR(p) model with p > 2. This can be answered by calling the function ar.os.rmse(. . . ) for different
p. Indeed, it turns out that AR(3) provides the best forecasts (although it does only marginally better than
AR(2)) for the recruitment time series and going further or in other words, choosing a more complex model
than AR(3) leads to over-fitting and ends up hurting the forecasting accuracy.
p.grid=1:8;
ar.out.sample.rmses=sapply(p.grid,ar.os.rmse);
plot(p.grid,ar.out.sample.rmses,xlab="order",type="b",pch=20,col="blue",main="Fig 2.2 Out-Sample RMSE");
1 2 3 4 5 6 7 8
23.0 23.5 24.0
Fig 2.2 Out−Sample RMSE
order
ar.out.sample.rmses
15
print(paste("Best AR Avg. Out-sample RMSE:",round(min(ar.out.sample.rmses),3)));
## [1] "Best AR Avg. Out-sample RMSE: 22.669"
In contrast, the in-sample RMSE, which only says how well the model fits to the data and often little about
its prediction accuracy, keeps decreasing with p,
ar.is.rmse<-function(p) {
isr=NULL;
for (year in seq(1963,1981,by=2)) {
past=window(rec,end=year);
fit.a=Arima(past,order=c(p,0,0));
isr=c(isr,RMSE(fit.a$residuals));
}
isr=mean(isr);
return(isr);
}
ar.in.sample.rmses=sapply(p.grid,ar.is.rmse);
plot(p.grid,ar.in.sample.rmses,xlab="order",type="b",pch=20,col="red", main="Fig 2.3 In-Sample RMSE");
1 2 3 4 5 6 7 8
9.0 9.4 9.8
Fig 2.3 In−Sample RMSE
order
ar.in.sample.rmses The above plot illustrates why building good forecasting models requires looking at out-sample metrics and
why as a forecaster, one has to be careful not to fall for models that look tempting in terms of in-sample
metrics.
2.3 Non-stationarities
A stationary time series is one whose statistical properties such as mean, variance, etc. do not change over
time. Most statistical models assume that the time series is stationary. A stationarized series is easier to
predict at least in principle, we simply predict that its statistical properties will be the same as they have
been in the past!
16
Trend is the most common source of non-stationarity in time series. This is referred to as trend non-stationarity,
which essentially implies that the mean either increases or decreases with time. The authorized-to-captured
sales ratios for Brazil discussed in chapter 1 is an example of trend non-stationarity process, where linear
regression was used to fit to the increasing mean. Effective application of stationary AR models or any
stationary time series model requires the time series to be stationary.
We can actually detrend the authorized-to-captured sales ratios to achieve approximate stationarity and then
apply AR models,
load("br_auth_sales.Rdata");
fit2.2.0=tslm(br_auth_sales~trend);
br_auth_sales_residuals=resid(fit2.2.0);
fit2.2=Arima(br_auth_sales_residuals,order=c(3,0,0));
plot(forecast(fit2.2,level=90,h=5),
main="Fig 2.4 AR(3) Detrended Br Auth-to-Captured Ratio Forecasts");
Fig 2.4 AR(3) Detrended Br Auth−to−Captured Ratio Forecasts
2010 2011 2012 2013 2014
−0.06 −0.02 0.02
The forecasts for the detrended time series can now be added back to the linear regression-based forecasts
discussed in Chapter 1 to forecast the original time series. However in Chapter 5, we shall see that explicit
detrending is hardly necessary because AR model also aligns with the general structure of the linear model
and therefore it is possible to fit both (trend as well as AR terms) in one model.
Seasonality is the second most common source of non-stationarity in which case the time series is said to
have seasonal non-stationarities. Here the mean of the time series can oscillate between highs and lows over
time. Figure 2.5 shows the monthly number of births in New York city from January 1946 to December 1959,
which happens to have trend as well as seasonal non-stationarities. (The dataset is imported into R directly
from Rob Hyndman’s site: http://robjhyndman.com/tsdldata/data/nybirths.dat).
births=scan("http://robjhyndman.com/tsdldata/data/nybirths.dat")
births=ts(births, frequency = 12, start = c(1946, 1));
plot(births, type="l", main="Fig 2.5 Monthly NYC births");
17
Fig 2.5 Monthly NYC births
Time
births
1946 1948 1950 1952 1954 1956 1958 1960
20 22 24 26 28 30
This is a dataset where direct application of AR models will not lead to effective forecasts. We will revisit
trend or seasonal non-stationarities in chapter 4, where we will show how it is possible to apply stationary
models to non-stationary time series.
In addition to these two forms of stationarity AR(p) models on their own can be non-stationary. For example,
an AR(1) model is non-stationary if |φ1| ≥ 1 (Higher-order AR processes are non-stationary if the roots of
the polynomial 1 − φ1z − φ2z
2 − . . . − φpz
p = 0 are inside or on the unit circle). The case where φ1 = 1 is
referred to as a random walk. We will not go into the mathematical details, but it is important to note that
a random walk is non-stationary because its variance is not constant but rather grows linearly with time
(Higher-order AR processes can similarly have random walks if any root of the characteristic polynomial
1 − φ1z − φ2z
2 − . . . − φpz
p = 0 falls on the unit circle). For the same reason, AR models with φ > 1 are also
non-stationary. In this case, however, the variance grows faster than a random walk.
Many business and economic time series may be non-stationary because they are pure random walks or may
have random walks embedded in them. In such cases, the time series is said to have unit roots.
18
Chapter 3. Simple Moving Averages and Exponential Smoothing
by Shubhankar Ray, SIMS Forecasting
In previous chapters, we discussed time series models based on linear regression and AR processes. Time
series modeling, in addition to forecasting, can provide better understanding of the properties of time series.
However, when one is only interested in simple, cheap and automatic forecasting, sometimes simple ad-hoc
methods like simple moving averages (SMA) or exponential smoothing can be very effective.
The basic assumption behind SMA and exponential smoothing is that the time series is locally stationary
with a slowly varying mean. This allows us to take the moving average, i.e. the average of the last few time
points, as a simple forecast of the mean for the near future.
A moving average produces a smoothed version of the original series by smoothing out the fluctuations. The
degree of smoothing depends on the length of the moving window (or the number of recent points used for
calculating the average) & may have to be varied or tuned depending on the time series.
options(warn=-1);
suppressMessages(library(forecast));
suppressMessages(library(astsa));
RMSE<-function(x,y=NULL){
if (is.null(y)){
rmse=sqrt(mean(x^2))
} else {
rmse=sqrt(mean((x-y)^2))
}
return(rmse);
}
3.1 Simple Moving Average
Simple moving average generates the forecasts by averaging the m most recent observations,
Yˆ
t+k =
1
m
(Yt + Yt−1 + · · · + Yt−m+1), k = 1, 2, . . .
Note that if m = 1, the SMA is equivalent to the random walk model, i.e. we just carry forward the last
observation as the forecast. If m is very large, the SMA is equivalent to taking the overall mean of the time
series. As with any forecasting method, one needs to find the optimal value of m that leads to the best
forecasts.
Let us first apply the random walk model or SMA(1) to the recruitment series and see how well it performs.
To do this we will first write a function for calculating the average out-sample RMSE,
sma.os.rmse<-function(m,h=6) {
osr=NULL;
for (year in seq(1963,1981,by=2)) {
past=window(rec,end=year);
future=window(rec,start=year)[seq(1+1,1+h)];
mn=mean(rev(past)[seq(m)]);
osr=c(osr,RMSE(rep(mn,h),future));
}
osr=mean(osr);
return(osr);
19
}
data(rec);
print(paste("Avg. Out-Sample RMSE:",round(sma.os.rmse(1),2)));
## [1] "Avg. Out-Sample RMSE: 25.64"
We see that SMA(1) does not perform as well as the best AR model, but the difference is not large given
the simplicity of SMA. Indeed it is this simplicity of averaging methods that makes them so appealing for
forecasting .
The next obvious question is whether increasing the order of averaging leads to better numbers. Like chapter
2, we will repeat the calculation of out-sample errors for m = 1, . . . , 8,
m.grid=1:8;
sma.out.sample.rmses=sapply(m.grid,sma.os.rmse);
plot(m.grid,sma.out.sample.rmses,xlab="order",type="b",pch=20,col="blue",
main="Figure 3.1 Out-sample RMSE");
1 2 3 4 5 6 7 8
26 28 30 32 34
Figure 3.1 Out−sample RMSE
order
sma.out.sample.rmses
print(paste("Best SMA Avg. Out-sample RMSE:",round(min(sma.out.sample.rmses),3)));
## [1] "Best SMA Avg. Out-sample RMSE: 25.635"
It turns out that going beyond m = 1 does not help the forecasts.
plot(rec,type="l",col="blue",main="Figure 3.2 SMA(1) forecast");
fcst=ts(rep(mean(rev(rec)[1:4]),24),start=c(1987,10),frequency=12)
lines(fcst,type="l",col="red");
20
Figure 3.2 SMA(1) forecast
Time
rec
1950 1960 1970 1980
0 20 40 60 80 100
Note that the forecasts from the SMA model are a horizontal straight line. Also the confidence limits for
SMA (not shown here) forecasts do not get wider as the forecasting horizon increases. This obviously does
not make sense! Unfortunately, methods like SMA do not have an underlying statistical theory to allow the
calculation of proper confidence bands over time.
3.2 Simple Exponential Smoothing
SMA has the undesirable property that it treats the last m observations equally and completely ignores all
preceding observations. Intuitively, the weight of past observations should be decayed - for example, the most
recent observation should get a little more weight than 2nd most recent, and the 2nd most recent should get
a little more weight than the 3rd most recent, and so on.
Simple exponential smoothing (SES) achieves this by a simple recursive procedure - let Yˆ
t+1 be the current
local mean estimated from data up to the present, its values at time t is computed recursively from its own
previous value as,
Yˆ
t+1 = αYt + (1 − α)Yˆ
t.
Thus the current smoothed value is a weighted average of the previous smoothed value and the current
observation, where the smoothing parameter α ∈ (0, 1) controls the closeness to the most recent observation.
Applying the above expression repeatedly leads to an infinite sum,
Yˆ
t+1 = α(Yt + (1 − α)Yt−1 + (1 − α)
2Y
2
t−2 + . . .)
which shows that SES gives exponentially decaying weights to older observations. When α = 1, SES is the
same as the random walk model and α = 0 gives the mean model. With SES we try to adjust the smoothing
parameter α to achieve the best forecasting accuracy.
Let us start by applying the SES(0.5) to the recruitment time series.
ses.os.rmse<-function(alpha,h=6) {
osr=NULL;
for (year in seq(1963,1981,by=2)) {
21
past=window(rec,end=year);
future=window(rec,start=year)[seq(1+1,1+h)];
fit=ses(rec, h=h, alpha=alpha, initial="simple");
osr=c(osr,RMSE(forecast(fit,h=h)$mean,future));
}
osr=mean(osr);
return(osr);
}
print(paste("Avg. Out-Sample RMSE:",round(ses.os.rmse(0.5),2)));
## [1] "Avg. Out-Sample RMSE: 37.93"
The SES(0.5) doesn’t perform as good as the SMA models explored above, but may be there is an α between
0 and 1, which does better. We will do a simple grid search in the unit interval to choose α which might lead
to better SES forecasting accuracies.
alpha.grid=seq(0,1,by=0.005);
ses.out.sample.rmses=sapply(alpha.grid,ses.os.rmse);
plot(alpha.grid,ses.out.sample.rmses,xlab="alpha",type="b",pch=20,col="blue",
main="Figure 3.3 Out-sample RMSE");
0.0 0.2 0.4 0.6 0.8 1.0
25 30 35 40 45
Figure 3.3 Out−sample RMSE
alpha
ses.out.sample.rmses print(paste("Best alpha:",round(alpha.grid[ses.out.sample.rmses==min(ses.out.sample.rmses)],3)));
## [1] "Best alpha: 0.115"
print(paste("Best SES Avg. Out-sample RMSE:",round(min(ses.out.sample.rmses),3)));
## [1] "Best SES Avg. Out-sample RMSE: 24.917"
22
Figure 3.3 shows that α = 0.115 for which SES performs better than SMA for the recruitment time series
(the avg. out-sample RMSE is still not as good as the number 22.619 of the best AR model).
fit_ses=ses(rec, alpha=0.115, initial="simple")
plot(forecast(fit_ses),type="l",pch=20,col="blue",
main="Figure 3.4 SES(0.115) forecasts");
Figure 3.4 SES(0.115) forecasts
1950 1960 1970 1980 1990
0 20 40 60 80
As with SMA the forecasts from SES are a horizontal straight line. However, note that the confidence intervals
now diverge in a reasonable-looking fashion. We will see in the later chapters that SES is actually a special
case of an ARIMA model & the statistics of these models provides a sound basis for calculating confidence
intervals.
3.3 SES for trend and seasonal non-stationary time series
Several extensions to SES have been contrived for time series with trend and seasonality. These methods
are collective referred to as Double (or Triple) Exponential Smoothing. These methods may work in certain
situations, but they have tendency to become increasingly ad-hoc as they build upon SES to explain more
time series characteristics. We will not get into the details of these methods, but rather show in the next
chapter how forecasting methods based on AR (or ARMA) models can be extended naturally to accommodate
trends or seasonal structure.
SES has several advantages compared to AR (or the ARMA covered next) models, but this simplicity can
also lead to inflexibility. In contrast the models we will cover in the next chapters can be extended and
generalized naturally to model very complex time series.
23
Chapter 4. ARMA and MA models
by Shubhankar Ray, SIMS Forecasting
In chapter 2, we looked at the AR model as extensions of regression where lagged values of Y serve as
predictors,
Yt = φ0 + φ1Yt−1 + φ2Yt−2 + . . . + φpYt−p + t.
Alternatively, we can write Yt = Xtβ + t where Xt = (1, Yt−1, Yt−2, . . . , Yt−p) and β = (φ0, φ1, φ2, . . . , φp)
0
.
Stacking these equations for all t leads to the ordinary linear regression (OLS),
Y = Xβ + .
If in addition to their independence, the error terms are normally distributed, then the covariance matrix of
the error vector is diagonal, i.e. cov() = σ
2
I, where σ
2
is the error variance.
In many time series, however, this assumption can be unrealistic particularly when one is using an AR model
with a small p (increasing p or adding more lagged terms can sometimes help to make the errors independent).
This is because the errors t are just nuisance terms that are used to represent the unknown (unobserved or
unregistered) factors influencing the time series and some of these factor’s past values may have lingering
effects on the time series. For example, in the LA pollution time series, if the cardiovascular mortality was
forecasted on its own, then the errors may encapsulate the effects of temperature or particular levels into the
future.
4.1 ARMA(p, q) models
When dependence on past error terms is suspected, the AR model can be extended by adding lagged error
terms. Such extensions are referred to as the auto-regressive moving average or ARMA(p, q) models and are
given by
Yt = φ0 + φ1Yt−1 + . . . + φpYt−p + t + ψ1t−1 + . . . + ψqt−q
For example, we can fit an ARMA(3,1) model which looks like
Yt = φ0 + φ1Yt−1 + φ2Yt−2 + φ3Yt−3 + t + ψ1t−1
to the recruitment time series by using Arima(. . . ) function in the forecast package.
options(warn=-1);
suppressMessages(library(astsa));
suppressMessages(library(forecast));
fit4.1=Arima(rec,order=c(3,0,1));
print(coef(fit4.1));
## ar1 ar2 ar3 ma1 intercept
## 0.4360047 0.7663033 -0.4122687 0.9219869 61.8902084
plot(forecast(fit4.1,level=90),
main="Figure 4.1 ARMA(3,1) Forecasts for Recruitment");
24
Figure 4.1 ARMA(3,1) Forecasts for Recruitment
1950 1960 1970 1980 1990
0 20 40 60 80
As an aside note that the OLS form can no longer be used for ARMA(p, q) models. The dependence or
correlation between error terms is amenable to the generalized least squares or GLS form, where one solves
the same linear equation as OLS but with the non-diagonal covariance for errors, i.e. cov() = Σ.
As before we would like to check if this model has a better forecasting performance than the AR(3) model
and write a function to average out-sample RMSEs for ARMA models.
RMSE<-function(x,y=NULL){
if (is.null(y)){
rmse=sqrt(mean(x^2))
} else {
rmse=sqrt(mean((x-y)^2))
}
return(rmse);
}
arma.os.rmse<-function(p,q,h=6) {
osr=NULL;
for (year in seq(1963,1981,by=2)) {
past=window(rec,end=year);
future=window(rec,start=year)[seq(1+1,1+h)];
fit=Arima(past,order=c(p,0,q));
osr=c(osr,RMSE(forecast(fit,h)$mean,future));
}
osr=mean(osr);
return(osr);
}
out.sample.mse4.1=arma.os.rmse(p=3,q=1);
print(paste("Avg. Out-Sample RMSE:",round(out.sample.mse4.1,2)));
## [1] "Avg. Out-Sample RMSE: 22.87"
This number is obviously worse than the best AR(3) model. But its worth looking at other ARMA models
with roughly 3 (or p + q = 3) parameters,
25
pq.grid=list();
pq.grid[[1]]=c(0,1);
pq.grid[[2]]=c(0,2);
pq.grid[[3]]=c(0,3);
pq.grid[[4]]=c(1,1);
pq.grid[[5]]=c(1,2);
pq.grid[[6]]=c(1,3);
pq.grid[[7]]=c(2,1);
pq.grid[[8]]=c(2,2);
pq.grid[[9]]=c(2,3);
arma.out.sample.rmses=sapply(pq.grid,function(pq){
print(paste(pq[1],pq[2]))
arma.os.rmse(p=pq[1],q=pq[2])
})
## [1] "0 1"
## [1] "0 2"
## [1] "0 3"
## [1] "1 1"
## [1] "1 2"
## [1] "1 3"
## [1] "2 1"
## [1] "2 2"
## [1] "2 3"
print(paste("Best ARMA Out-Sample RMSE:",round(min(arma.out.sample.rmses),2)));
## [1] "Best ARMA Out-Sample RMSE: 22.14"
print(paste("Best ARMA Model (p,q):",paste(pq.grid[[which.min(arma.out.sample.rmses)]],collapse=",")));
## [1] "Best ARMA Model (p,q): 1,2"
and there is indeed an ARMA model that performs slightly better than the best AR model. The improvement
is somewhat small, but this is a generally feature of all predictive models where the incremental gains achieved
from more complicated models diminish with time. In this case, however, the improvement comes from a
model of equal complexity, i.e. ARMA(1,2) which requires the estimation of 3 parameters like the AR(3)
model.
Statistically, at least, the complexity is given by the number of unknown (or estimated) parameters in the
model and from the above example it appears that the ARMA models provide more bang for the buck. This
is not a coincidence, but in many time series studies ARMA(p, q) can provide better forecasts than more
complex purely autoregressive (AR(p
∗
)) or moving average (ARMA(0, q∗
)) models, even when p + q < p∗ or
p + q < q∗
, respectively.
Note that ARMA(0, q) models naturally give rise to purely moving average MA(q) models, the same way as
ARMA(p, 0) models lead to AR(p) models.
4.2 Stationarity of ARMA processes
Recall from chapter 2 that AR processes are stationary under certain constraints on the coefficients {φi}. MA
processes, on the other hand, are always stationary for all values of the coefficients {ψj}. The implication
26
is that the stationarity of ARMA processes can be guaranteed as long as the component AR process is
stationarity. In other words, the same set of constraints on the coefficients {φi} leads to stationarity of AR
as well as ARMA processes.
27
Chapter 5. Static Trend and Seasonal Patterns
by Shubhankar Ray, SIMS Forecasting
In general, time series with trend or seasonal patterns have to be preprocessed (to render them approximately
stationary) before one can model them using with stationary time series models. To illustrate these steps, we
will revisit the example of NYC births time series shown in chapter 2 and apply the stl(. . . ) function for
time-series decomposition,
births=scan("http://robjhyndman.com/tsdldata/data/nybirths.dat")
births=ts(births, frequency = 12, start = c(1946, 1));
births.decomposed=stl(births,s.window=12);
plot(births.decomposed,main="Figure 5.1 Decomposition of Monthly NYC births",range.bars=F)
Figure 5.1 Decomposition of Monthly NYC births
20 24 28
data
−2 0 1
seasonal
22 24 26 28
trend
−1.5 0.0 1.5
1946 1948 1950 1952 1954 1956 1958 1960
remainder
time
Figure 5.1 shows the trend and seasonal components in the time series as well as the residual time series.
The latter clearly looks much more stationary, at least compared to the original time series.
Note that trend component in this figure is not a straight line. The reason is that in many time series the
trend may not be static and can vary with time, which is why the stl(. . . ) function tries to fit the trend as a
slowly-varying curve. For purposes of modeling, however, the number of births in NYC since 1950 seems to
have grown at a steady rate and there also seems to be a very repetitive and almost fixed annual seasonal
pattern. In the following section, we will try to model this time series with the assumption that this trend
and seasonal pattern will prevail in the near future.
5.1 ARMA models with trend and seasonal non-stationarities
In presence of static trends and seasonal patterns, one can fit a regression model with ARMA components
plus regressors for time and seasonal indices. Given a known seasonal profile s(t) (sometimes s(t) is referred
28
to as the seasonal dummy and typically one enforces the constraint P
s
t = 0 over one seasonal period for
identifiability), we can solve the regression,
Yt = θ1t + θ2s(t) + φ0 + φ1Yt−1 + . . . + φpYt−p + t + ψ1t−1 + . . . + ψqt−q
using GLS or GLS-like estimation procedures. To model NYC births, we will use the seasonal profile s(t)
that is available from the output of the stl(. . . ) function,
suppressMessages(library(forecast));
print(str(births.decomposed));
## List of 8
## $ time.series: mts [1:168, 1:3] -0.484 -1.96 1.023 -0.664 0.281 ...
## ..- attr(*, "dimnames")=List of 2
## .. ..$ : NULL
## .. ..$ : chr [1:3] "seasonal" "trend" "remainder"
## ..- attr(*, "tsp")= num [1:3] 1946 1960 12
## ..- attr(*, "class")= chr [1:3] "mts" "ts" "matrix"
## $ weights : num [1:168] 1 1 1 1 1 1 1 1 1 1 ...
## $ call : language stl(x = births, s.window = 12)
## $ win : Named num [1:3] 12 21 13
## ..- attr(*, "names")= chr [1:3] "s" "t" "l"
## $ deg : Named int [1:3] 0 1 1
## ..- attr(*, "names")= chr [1:3] "s" "t" "l"
## $ jump : Named num [1:3] 2 3 2
## ..- attr(*, "names")= chr [1:3] "s" "t" "l"
## $ inner : int 2
## $ outer : int 0
## - attr(*, "class")= chr "stl"
## NULL
seasonality=births.decomposed$time.series[,1];
fit5.1=Arima(births,
order=c(1,0,1), #ARMA(1,1)
include.drift=TRUE, #Add Trend
xreg=seasonality #Add seasonal estimate from
#the 1st column of births.decomposed$time.series
)
print(fit5.1);
## Series: births
## ARIMA(1,0,1) with non-zero mean
##
## Coefficients:
## ar1 ma1 intercept drift seasonality
## 0.8654 0.0616 22.6697 0.0305 1.0127
## s.e. 0.0599 0.1144 0.7192 0.0071 0.0341
##
## sigma^2 estimated as 0.3426: log likelihood=-149.14
## AIC=310.27 AICc=310.79 BIC=329.01
29
plot(forecast(fit5.1,h=12,xreg=tail(seasonality,12),level=90),
main="Fig 5.2 Forecasts for NYC Births");
Fig 5.2 Forecasts for NYC Births
1950 1955 1960
20 22 24 26 28 30
Straightforward extensions of the above piece of code can be used for model selection (based on out-sample
RMSEs) and find the best ARMA(p, q) model along with trend and seasonal terms.
5.2 Variance Stabilizing Transforms
Our next example shown in Figure 5.3 is a classic airline passengers time series where, in addition to the
mean, the increasing seasonal oscillations causes the variance to change with time.
data(AirPassengers);
plot(AirPassengers, type="l", ylab=NULL,
main="Fig 5.3 Monthly totals of international airline passengers");
30
Fig 5.3 Monthly totals of international airline passengers
Time
1950 1952 1954 1956 1958 1960
100 300 500
Before we can model this time series, we will first have to apply a variance stabilizing transformation (such
as a log-transformation). Figure 5.4 shows how log-transforming the ariline passengers time series helps to
stabilize the variance.
plot(log(AirPassengers), type="l", ylab=NULL,
main="Fig 5.4 Monthly Log-totals of international airline passengers");
Fig 5.4 Monthly Log−totals of international airline passengers
Time
1950 1952 1954 1956 1958 1960
5.0 5.5 6.0 6.5
We will use a model similar to the one used for the NYC births time series to the log-transformed airline
time series and during forecasting we will apply the inverse or exponential transformation to revert back to
the original scale,
31
seasonality=stl(log(AirPassengers),s.window=12)$time.series[,1];
fit5.2=Arima(AirPassengers,
order=c(1,0,1), #ARMA(1,1)
include.drift=TRUE, #Add Trend
xreg=seasonality, #Add seasonal estimate from
#the 1st column of births.decomposed$time.series
lambda=0 #lambda=0 corresponds to a log-transformation
)
print(fit5.2);
## Series: AirPassengers
## ARIMA(1,0,1) with non-zero mean
## Box Cox transformation: lambda= 0
##
## Coefficients:
## ar1 ma1 intercept drift seasonality
## 0.9231 -0.3498 4.8195 0.0099 1.0105
## s.e. 0.0373 0.0955 0.0347 0.0004 0.0223
##
## sigma^2 estimated as 0.0008543: log likelihood=303.74
## AIC=-595.48 AICc=-594.86 BIC=-577.66
plot(forecast(fit5.2,h=12,xreg=tail(seasonality,12),level=90,lambda=0),
main="Fig 5.5 Forecasts for Airline Passengers", ylab=NULL);
Fig 5.5 Forecasts for Airline Passengers
1950 1952 1954 1956 1958 1960 1962
100 300 500 700
Stabilizing transformations can be very useful in moulding the data to meet the model assumptions and they
find widespread use in forecasting. The ideas covered so far can be applied as it is or with minor changes
to a wide variety of datasets. Let us now consider the weekly total unit sales of Baby Apparel items at
Walmart.com (stored as a ts object in the file baby_apparel.Rdata) since the beginning of 2010. Like the
airline passengers data, we will plot baby apparel sales on the original and the logarithmic scale,
32
load("baby_apparel.Rdata")
plot(baby_apparel, type="l", ylab=NULL, main="Fig 5.6 Walmart.com Baby Apparel Sales");
Fig 5.6 Walmart.com Baby Apparel Sales
Time
2010 2011 2012 2013 2014 2015
0 50000 150000
plot(log(baby_apparel), type="l", ylab=NULL, main="Fig 5.7 Walmart.com Baby Apparel Log-Sales");
Fig 5.7 Walmart.com Baby Apparel Log−Sales
Time
2010 2011 2012 2013 2014 2015
9 10 11 12
From figures 5.6 and 5.7 is clear that the baby apparel sales again has to be modeled in the log-domain. We
can repeat the steps used for the airline passengers data to get the forecasts for baby apparel sales,
33
seasonality=stl(log(baby_apparel),s.window=52)$time.series[,1];
fit5.3=Arima(baby_apparel,
order=c(1,0,1), #ARMA(1,1)
include.drift=TRUE, #Add Trend
xreg=seasonality, #Add seasonal estimate from
#the 1st column of births.decomposed$time.series
lambda=0 #lambda=0 corresponds to a log-transformation
)
print(fit5.3);
## Series: baby_apparel
## ARIMA(1,0,1) with non-zero mean
## Box Cox transformation: lambda= 0
##
## Coefficients:
## ar1 ma1 intercept drift seasonality
## 0.8233 -0.2611 8.9997 0.0071 1.0006
## s.e. 0.0679 0.1423 0.0731 0.0005 0.0373
##
## sigma^2 estimated as 0.02125: log likelihood=131.43
## AIC=-250.86 AICc=-250.53 BIC=-229.49
plot(forecast(fit5.3,h=52,xreg=tail(seasonality,52),level=90,lambda=0),
main="Fig 5.8 Walmart.com Baby Apparel Sales Forecasts", ylab=NULL);
Fig 5.8 Walmart.com Baby Apparel Sales Forecasts
2010 2011 2012 2013 2014 2015 2016
0e+00 2e+05 4e+05
5.3 Time series with multiple static seasonal patterns
The above ideas can be extended to time series with multiple seasonal patterns and we don’t have to go
too far to find an example. In Walmart.com’s daily sales time series one can see weekly, annual as well as
monthly seasonal patterns. For multiple static seasonal patterns, it is often possible to estimate separate
seasonal dummies s1(t), s2(t), . . . defined over different time periods and plug them alongside ARMA models
for forecasting.
34
Chapter 6. ARIMA models
by Shubhankar Ray, SIMS Forecasting
In Chapter 5, we discussed models unifying the components of static trend, static seasonal structure & ARMA
processes for forecasting in many practical time series. This strategy, however, does not work with time series
with unit roots (see Chapter 2).
Time series with unit roots can be stationarized by differencing, i.e. instead of directly modeling the series
Y1, Y2, . . . we work with the finite-differenced series Y2 − Y1, Y3 − Y2, . . .. In common time-series parlance, we
use ‘differencing to used to get rid of unit roots’.
6.1 ARIMA(p, d, q) models
Put simply ARIMA stands for ARMA models applied to differenced time series, where the parameter d refers
to the number of differencing steps required to stationarize the time series. It turns out that most practical
time series can be stationarized by one differencing step and only in rare cases do we need to use d > 1.
ARIMA models initially produce forecasts of differences, which are later integrated (opposite of differencing)
back to get the forecasts of the actual time series. The letter I in ARIMA refers to this step of integration.
Sometimes it can be hard to tell the difference between a series that is trend-stationary from one that is
difference-stationary. In particular, removing a linear trend does not solve the non-stationarity problem if the
series is actually difference stationary. However, choosing not to difference a series when in fact differencing is
required can lead to serious consequences such as spurious regression or in plain words, the estimated model
coefficients may be invalid (Unnecessary differencing, which has the benefit of at least ensuring stationarity,
has far less serious consequences: it can lead to over conservative forecast intervals).
Figure 6.1 shows a global temperature index from 1880-2009. The index is defined as the deviations in
centigrade from average temperatures from 1951-1980. This data is taken from the R package “astsa”,
options(warn=-1);
suppressMessages(library(astsa));
suppressMessages(library(forecast));
plot(gtemp, type="l", xlab=NULL, main="Fig 6.1 Global Temperature Index");
Fig 6.1 Global Temperature Index
gtemp
1880 1900 1920 1940 1960 1980 2000
−0.4 0.0 0.2 0.4 0.6
Overall there has been an upward trend in the global temperatures since the past century-and-half; and we
will fit a linear regression as in Chapter 1,
35
fit6.1=lm(gtemp~1+time(gtemp));
summary(fit6.1)$r.squared;
## [1] 0.7510954
The R2 of 0.75 (i.e. ~75% explained variation) points to a reasonable fit, but it is not as good as the fit in
the first chapter. This is probably to be expected from the noise levels in the Figure 6.1 which seem to be
higher than the noise in the US net electricity generation series in Figure 1.1. We will therefore dig deeper
and try to check the model assumptions by looking at the residual time series (i.e. Y − Yˆ ).
plot(resid(fit6.1),type="l",xlab=NULL,main="Fig 6.2 Global temperature residuals");
abline(h=0,lty=3);
0 20 40 60 80 100 120
−0.3 −0.1 0.1 0.3
Fig 6.2 Global temperature residuals
Index
resid(fit6.1)
First, there is no repetitive deterministic pattern in these residuals, which means that we cannot use seasonal
adjustment to stationarize the time series. Second, the time series does not revert to its mean (the mean of
residuals is always zero) quickly enough. Both these findings point towards the need of unit roots.
These characteristics are no longer present in the differenced residual time series as shown next,
plot(diff(resid(fit6.1)),type="l",main="Fig 6.3 Differenced Global temperature residuals");
abline(h=0,lty=3);
36
0 20 40 60 80 100 120
−0.3 −0.1 0.1
Fig 6.3 Differenced Global temperature residuals
Index
diff(resid(fit6.1))
We will now fit this time series with an ARIMA(1,1,1) model,
suppressMessages(library(forecast));
fit6.2=Arima(gtemp,order=c(1,1,1));
coef(fit6.2);
## ar1 ma1
## 0.2255659 -0.7158195
As before we can employ a model selection procedure to find the ARIMA(p, 1, q) model for this dataset.
6.2 Diagnostics for Unit Roots
The previous example shows how one can use graphical methods to look for wandering behaviour that would
indicate difference non-stationarity. At times inferences based on graphical methods can be deceiving. In
theory, one can rely on so-called unit root tests such as Dickey-Fuller or Augmented Dickey-Fuller tests to get
a more definitive answer.
Another practically effective (but brute force) way is to compare the forecast accuracies of ARMA(p, q) and
ARIMA(p, 1, q) models (with or without trend). With enough samples, the more appropriate model show
generally stand out.
RMSE<-function(x,y=NULL){
if (is.null(y)){
rmse=sqrt(mean(x^2))
} else {
rmse=sqrt(mean((x-y)^2))
}
return(rmse);
}
arma.plus.trend.os.rmse<-function(p,q,h=6) {
37
osr=NULL;
for (year in seq(1960,2003,by=1)) {
past=window(gtemp,end=year);
future=window(gtemp,start=year)[seq(1+1,1+h)];
fit=Arima(past,order=c(p,0,q),include.drift=TRUE);
osr=c(osr,RMSE(forecast(fit,h)$mean,future));
}
osr=mean(osr);
return(osr);
}
arima.plus.trend.os.rmse<-function(p,q,h=6) {
osr=NULL;
for (year in seq(1960,2003,by=1)) {
past=window(gtemp,end=year);
future=window(gtemp,start=year)[seq(1+1,1+h)];
fit=Arima(past,order=c(p,1,q),include.drift=TRUE);
osr=c(osr,RMSE(forecast(fit,h)$mean,future));
}
osr=mean(osr);
return(osr);
}
pq.grid=list();
pq.grid[[1]]=c(0,1);
pq.grid[[2]]=c(0,2);
pq.grid[[3]]=c(0,3);
pq.grid[[4]]=c(1,1);
pq.grid[[5]]=c(1,2);
pq.grid[[6]]=c(1,3);
pq.grid[[7]]=c(2,1);
pq.grid[[8]]=c(2,2);
pq.grid[[9]]=c(2,3);
arma.plus.trend.out.sample.rmses=sapply(pq.grid,function(pq){
arma.plus.trend.os.rmse(p=pq[1],q=pq[2])
})
arima.plus.trend.out.sample.rmses=sapply(pq.grid,function(pq){
arima.plus.trend.os.rmse(p=pq[1],q=pq[2])
})
print(paste("Best ARMA Out-Sample RMSE:",
round(min(arma.plus.trend.out.sample.rmses),3)));
## [1] "Best ARMA Out-Sample RMSE: 0.135"
print(paste("Best ARMA Model (p,q):",
paste(pq.grid[[which.min(arma.plus.trend.out.sample.rmses)]],collapse=",")));
## [1] "Best ARMA Model (p,q): 2,3"
38
print(paste("Best ARIMA Out-Sample RMSE:",
round(min(arima.plus.trend.out.sample.rmses),3)));
## [1] "Best ARIMA Out-Sample RMSE: 0.123"
print(paste("Best ARIMA Model (p,1,q):",
paste(pq.grid[[which.min(arima.plus.trend.out.sample.rmses)]],collapse=",")));
## [1] "Best ARIMA Model (p,1,q): 2,3"
It seems that just by differencing we have managed to get a ~9% improvement in average out-sample RMSE!
Lets also take a look at the forecasts from the best ARMA and ARIMA models,
fit6.3=Arima(gtemp,order=c(2,0,3),include.drift=TRUE);
fit6.4=Arima(gtemp,order=c(2,1,3),include.drift=TRUE);
plot(forecast(fit6.3),main="ARMA(2,3) forecasts for Global Temperatures");
ARMA(2,3) forecasts for Global Temperatures
1880 1900 1920 1940 1960 1980 2000 2020
−0.4 0.0 0.4 0.8 plot(forecast(fit6.4),main="ARIMA(2,1,3) forecasts for Global Temperatures");
39
ARIMA(2,1,3) forecasts for Global Temperatures
1880 1900 1920 1940 1960 1980 2000 2020
−0.4 0.0 0.4 0.8
6.3 Relationship to Simple Exponential Smoothing
Exponential smoothing can be seen as a special case of ARIMA models, specifically the ARIMA(0,1,1) model.
An ARIMA(0,1,1) process can be written as,
Yt − Yt−1 = t + ψ1t−1
To forecast at time t + 1, we consider Yt+1 = Yt + t+1 + ψtt−1. But t+1 can be replaced by Yt+1 − Yˆ
t+1,
which means
Yˆ
t+1 = Yt + ψ1t = Yt + ψ1(Yt − Yˆ
t) = (1 + ψ1)Yt − ψ1Yˆ
t
Here setting 1 + ψt = α leads to the SES recursion of Chapter 3. ARIMA models therefore provide a more
general and flexible class of forecasting methods than SES.
40
Chapter 7. Time-varying seasonality & SARIMA models
by Shubhankar Ray, SIMS Forecasting
In chapter 5, we showed how time series with static seasonal patterns (i.e. when the size of the seasonal
fluctuations are roughly constant) can be modeled with ARMA processes. In many business and economics
time series, the magnitude or scale of seasonal fluctuations can vary with time. As an example, let us consider
a time series of monthly housing sales in the USA since 1973. This data is taken from the text “Forecasting:
Methods and Applications” by Makridakis, Wheelwright & Hyndman which comes with a R package called
“fma”.
options(warn=-1); #turning off unnecessary warning messages for this tutorial
suppressMessages(library(fma)); #suppressing unneeded messages while loading library
suppressMessages(library(forecast));
plot(hsales, type="l", main="Fig 7.1 Monthly Housing Sales");
Fig 7.1 Monthly Housing Sales
Time
hsales
1975 1980 1985 1990 1995
30 50 70 90
Figure 7.1 aligns with our common knowledge that housing sales peaks every summer before slowing down
during the winter. The differences between the lows and highs, however, seem to change across years and
regression with seasonal dummies (as described in Section 5) cannot be used to model this yearly variation.
In this case study, we will discuss one particular approach to the modeling of such time series using extensions
of ARIMA processes.
ARIMA models as discussed earlier depend on differencing to handle unit roots. SARIMA models extend this
idea to seasonal differencing, i.e. we difference the time series at a lag that corresponds to the length of the
seasonal cycle. Thus for the monthly housing data, SARIMA modeling would start by forming the differences
{Yt − Yt−12}. Time series that can be stationarized by seasonal differencing are said to have seasonal unit
roots.
plot(diff(hsales,lag=12), type="l",
main="Fig 7.2 Seasonally differences of Monthly Housing Sales");
41
Fig 7.2 Seasonally differences of Monthly Housing Sales
Time
diff(hsales, lag = 12)
1975 1980 1985 1990 1995
−30 −10 10 30
In Figure 7.2 seasonally differencing has eliminated the seasonal pattern in the data or in other words, we
have got rid of seasonal non-stationarities. However, the resulting series still seems to wander around quite a
bit (away from zero) that is a characteristic of time series with (non-seasonal) unit roots. When this happens,
one typically tries to form the non-seasonal differences of the seasonal differences and we say that the time
series has a unit root and a seasonal unit root. Figure 7.3 confirms the stationarizing effect of differencing
seasonal differences,
plot(diff(diff(hsales,lag=12)), type="l",
main="Fig 7.3 Differenced Seasonally differences of Monthly Housing Sales");
Fig 7.3 Differenced Seasonally differences of Monthly Housing Sales
Time
diff(diff(hsales, lag = 12))
1975 1980 1985 1990 1995
−15 −5
0
5 10
42
7.1 Seasonal or SARIMA(p, d, q)(P, D, Q) models
SARIMA modeling starts by taking seasonal differences and/or non-seasonal differences, but it also extends the
idea of auto-regression and moving-averages to seasonal lags. This is why SARIMA models are parameterized
by six parameters, the first three of which are the usual ARIMA parameters (p, d, q) and the rest are seasonal
counterparts (P, D, Q) defined over seasonal lags. As before, the differencing parameters d and D rarely
exceed 1.
Lets look at some of the special cases of the SARIMA parameterization,
1. For Non-seasonal time series, setting P = D = Q = 0 produces ARIMA(p, d, q) models and as mentioned
earlier this also includes simple exponential smoothing.
2. For purely seasonal time series, setting p = d = q = 0 produces SARIMA(P, D, Q) models.
3. In practice, however, there is no such a thing as a purely seasonal time series, because there is always
some information to be found in the past few time points. Thus the full SARIMA specification, with all
its six parameters, helps to incorporate the information from the immediate as well as the distant past.
7.2 Short-term vs Long-term forecasting
ARIMA models cannot be used for long-term forecasting because they cannot reproduce long-range patterns
such as seasonality (they are not designed to handle long-range non-stationarities). They however do handle
short-term non-stationarities pretty well and for this reason ARIMA models can be very effective for short-term
forecasting, even for seasonal time series.
The implication is that the best SARIMA model may differ depending on whether one is interested in
short-term or long-term forecasting! We will see if this is the case for the monthly housing sales data by
performing model-selection for short-term as well as long-term forecasts. To make this easier, we will write a
function to return the best SARIMA models with the smallest out-sample RMSE’s for a given number of
months-ahead forecasts,
RMSE<-function(x,y=NULL){
if (is.null(y)){
rmse=sqrt(mean(x^2))
} else {
rmse=sqrt(mean((x-y)^2))
}
return(rmse);
}
top.sarima.models<-function(h=12,top=5) {
#Calculate OSRMSE for a SARIMA model for h-step ahead forecasts
sarima.os.rmse<-function(p,d,q,P,D,Q,h) {
years=seq(1984,1993,by=1);
osr=rep(NA,length(years));
for (count in seq(length(years))) {
year=years[count];
past=window(hsales,end=year);
future=window(hsales,start=year)[seq(1+1,1+h)];
fit=Arima(past,order=c(p,d,q),seasonal=c(P,D,Q));
osr[count]=RMSE(forecast(fit,h)$mean,future);
}
osr=mean(osr);
43
return(osr);
}
#Define a grid of all possible SARIMA models
param.grid=expand.grid(p=seq(1,2),d=seq(0,1),q=seq(0,2),P=seq(0,1),D=seq(0,1),Q=seq(0,1))[-1,];
#Run sarima.os.rmse for each of the SARIMA models in the param.grid
results=apply(param.grid,1,function(pg){
os.rmse=try(sarima.os.rmse(p=pg[1],d=pg[2],q=pg[3],P=pg[4],D=pg[5],Q=pg[6],h=h),silent=TRUE);
if (class(os.rmse)!="try-error"){
return(data.frame(model=paste(pg,collapse=","),os.rmse=os.rmse));
} else {
return(data.frame(model=paste(pg,collapse=","),os.rmse=NA));
}
})
results=do.call("rbind",results);
results=results[order(results$os.rmse),];
#Return the top SARIMA models
print(sprintf("Top SARIMA(p,d,q,P,D,Q) Models for %d-month ahead forecasts:",h));
print(head(results,top));
}
top.sarima.models(h=1);
## [1] "Top SARIMA(p,d,q,P,D,Q) Models for 1-month ahead forecasts:"
## model os.rmse
## 93 1,0,2,1,1,1 2.342962
## 81 1,0,2,0,1,1 2.417112
## 85 1,0,0,1,1,1 2.420862
## 86 2,0,0,1,1,1 2.433054
## 89 1,0,1,1,1,1 2.433617
top.sarima.models(h=24);
## [1] "Top SARIMA(p,d,q,P,D,Q) Models for 24-month ahead forecasts:"
## model os.rmse
## 86 2,0,0,1,1,1 6.561046
## 89 1,0,1,1,1,1 6.561177
## 85 1,0,0,1,1,1 6.567804
## 93 1,0,2,1,1,1 6.614983
## 77 1,0,1,0,1,1 6.638903
This example shows that some of the top models are common between the two forecasting horizons but some
are different. Furthermore, for theoretical properties of the SARIMA models that will not be covered here,
the top SARIMA models tend to vary more between different forecasting horizons in the short-term (say,
between h = 1, 2, 3, etc) than in the long-term (say, h > 12).
An interesting observation one can make here is that none of the top models listed above seem to have a
non-seasonal unit root (d = 0)! This is somewhat counter-intuitive given that in Figure 7.2 and 7.3 we
observed that both non-seasonal and seasonal differencing were required to make the time series stationary.
This happens to be a common problem that the modeler faces when using models with a lot of parameters -
the best models or the best parameter values suggested by exploratory or visual analysis may not be helpful
in forecasting. Some of this has to do with the fact that models with a lot of parameters are not very well
44
understood (even theoretically) and there may exist some unintuitive parameter combinations that are able
to provide better forecasts than those indicated by exploratory analysis. This is also a reason why a modeler
or forecast should always used out-sample metrics to decide on the best model(s).
Figure 7.4 plots the forecasts for the best SARIMA models for 24 month ahead forecasts,
fit7.1=Arima(hsales,order=c(1,0,1),seasonal=c(1,1,1));
plot(forecast(fit7.1),main="Figure 7.4 Housing Sales forecasts from SARIMA model");
Figure 7.4 Housing Sales forecasts from SARIMA model
1975 1980 1985 1990 1995
20 40 60 80
7.3 Time-varing trend and multiple seasonal patterns
In Chapter 5, we discussed the fitting of static trends and seasonal patterns alongside ARIMA models. The
general form of these models allows the modeling of multiple static seasonal patterns as well. In contrast,
SARIMA models in their formulation are somewhat restrictive and they can only be used to model a single
time-varying seasonal pattern. SARIMA models, in particular, cannot be used to model time-varying trend
or even multiple time-varying seasonal patterns. For this, we have to look into special types of models which
are referred to as Dynamic Linear Models, some of which are covered in the next case study.
45
Chapter 8. Dynamic Linear Models
by Shubhankar Ray, SIMS Forecasting
As discusssed earlier, ARIMA models can be extended easily to handle time series with static trend and
seasonal patterns. When the seasonal pattern is time-varying one can make use of the SARIMA extensions,
but these models cannot be used with time-varying trends or more than one time-varying seasonal pattern.
The SARIMA family of models simply lack the flexibility to be of use in such situations. And even when
they can be used, it is generally not easy to give physical interpretation to the model coefficients.
Dynamic Linear Models, as the name suggests, are dynamic extensions of simple or static regression. Models
based on simple regression generally happen to be both robust and interpretable. This, for example, was the
reason why we modeled static trend and seasonal patterns as a regression along with the ARIMA machinery.
Intuitively, if the model coefficients were allowed to be updated dynamically with time, then it should also be
possible to model time series with dynamic non-stationarity patterns.
8.1 Local level model
This is the main idea behind DLMs as exemplified by the simplest local-level model,
yt = µt + t, t ∼ N(0, σ2
)
µt = µt−1 + δt, δt ∼ N(0, σ2
0
).
Here the first equation, also called the observational model, says that every observation yt has its own mean
µt as opposed to a static regresion which assumes constant mean µ. On its own this statement is perplexing,
because this will require the estimation of as many parameters as their are observations, which means that
the parameters are going to be almost as noisy as the observations themselves!
The second equation, called the innovation equation, makes sure that this is does not happen by forcing the
mean {µt} to depend on or sit around its previous value for every time t. Note that the mean series is not
deterministic but random and the amount of randomness is determined by the innovation variance σ
2
0
. The
innovation variance controls the smoothness of the fitted mean process, for example, when σ
2
0 → 0 the mean
process becomes constant which is smoothing at its extreme and for large values of σ
2
0
the mean process ends
up matching the observations completely which can be seen as under-smoothing.
8.2 Relationship to ARIMA models
It turns out that the local level model is not completely unrelated to ARIMA models. For example, the local
level model directly implies the relation,
yt − yt−1 = µt − µt−1 + t − t−1, or
∆yt = δt + t − t−1
which is actually a special case of the ARIMA(0,1,1) or simple exponential smoothing. From this equivalence,
it helps to think of the innovation equation as a way of incorporating unit roots into the model. Similar
connections can be made for other DLM models that will be covered in later sections.
8.3 Local linear model
Local linear model is the natural extension of the local level model for handling time-varying trends,
yt = β0,t + tβ1,t + t, t ∼ N(0, σ2
)
β0,t = β0,t−1 + δ0,t, δ0,t ∼ N(0, σ2
0
)
β1,t = β1,t−1 + δ1,t, δ1,t ∼ N(0, σ2
1
)
46
where in addition to a time varying mean β0 , we are allowing the coefficient of the slope β1 to change with
time. The amount of change from one time point to another is controlled by the innovation variances σ
2
0 and
σ
2
1
.
In DLMs there are often multiple ways of doing the same thing. For example, the following could be an
alternate model for handling time-varying trends,
yt = β0,t + t, t ∼ N(0, σ2
)
β0,t = β0,t−1 + β1,t + δ0,t, δ0,t ∼ N(0, σ2
0
)
β1,t = β1,t−1 + δ1,t, δ1,t ∼ N(0, σ2
1
)
where the two innovation equations are generally expressed in a united matrix equation as

β0,t
β1,t 
=

1 1
1 0   β0,t−1
β1,t−1

+

δ0,t
δ1,t 
,

δ0,t
δ1,t 
∼ N

0
0
,

σ
2
0 0
0 σ
2
1
 .
8.4 Seasonal Models
Seasonal modeling using DLMs can be approached in several ways, one of which tries to incorporate seasonal
unit roots like SARIMA models. For a weekly time series with annual seasonal pattern, a SARIMA-like DLM
would look like,
yt = β0,t + β1,t + t, t ∼ N(0, σ2
)
β0,t = β0,t−1 + δ0,t, δ0,t ∼ N(0, σ2
0
)
β1,t = β1,t−52 + δ1,t, δ1,t ∼ N(0, σ2
1
).
Here we are assuming that the mean process has two components, one of which is a local component and the
other is a long-term seasonal component.
DLMs are generally used to model time series with complex trend or seasonal patterns and complex time
series often tend to have a lot of missing data. For example, the sales time series of individual SKUS selling
at Walmart.com can have entire time segments missing when the item goes out-of-stock and if the modeler
(naively) if one decides to use an AR(p) model for forecasting, then every missing point leads to p missing
forecasts! In the same way, the seasonal DLM shown above would lead to 2 missing forecasts. Modeling of
time series with missing data requires special care, in particular, it is generally beneficial to rely on models
with fewer lagged terms whenever possible.
An alternative route to seasonal modeling using DLMs involves the use of known or pre-estimated seasonal
dummies,
yt = β0,t + s(t)β1,t + t, t ∼ N(0, σ2
)
β0,t = β0,t−1 + δ0,t, δ0,t ∼ N(0, σ2
0
)
β1,t = β1,t−1 + δ1,t, δ1,t ∼ N(0, σ2
1
),
and this version leads to only one missing forecast for every missing point in the time series.
Furthermore, this form can be extended to model more than one time-varying seasonal component,
yt = β0,t + s1(t)β1,t + s2(t)β2,t + . . . + t, t ∼ N(0, σ2
)
β0,t = β0,t−1 + δ0,t, δ0,t ∼ N(0, σ2
0
)
β1,t = β1,t−1 + δ1,t, δ1,t ∼ N(0, σ2
1
)
β2,t = β2,t−1 + δ2,t, δ2,t ∼ N(0, σ2
2
)
.
.
. =
.
.
.
Of course, with the flexibility of DLMs, one has to be careful not to add in arbitrarily many terms to try and
model everything because this will again lead to the problem of over-fitting.
47
8.5 Forecasting with DLMs
The innovation equation in the local level model represents the modeler’s prior belief that the current mean
µt will be close to its previous value µt−1. We can also associate a prior distribution with this equation,
P(µt|µt−1) = N(µt−1, σ2
0
),
which says that given its previous value µt−1, the current µt sits around it with a standard deviation of σ0.
Another distribution, referred to as the likelihood, can be attached to the observational equation,
P(yt|µt) = N(µt, σ2
),
which says that given µt, the observation yt sits around it with a standard deviation of σ. Of course in all of
this, we are assuming that the variances σ
2 and σ
2
0 are known.
Furthermore, once yt is observed, the Bayes theorem can provide the posterior distribution of µt,
p(µt|yt) = P(yt|µt)P(µt|µt−1)
R
P(yt|µt)P(µt|µt−1)dµt
= N

wyt + (1 − w)µt, wσ2

, where w =
σ
2
1
σ
2 + σ
2
1
The posterior mean represents a shift from our subjective prior belief that µt sits around its previous value to
something that is more objective and depends on yt.
The above discussion can be used to motivate a simple sequential algorithm, where we initialize P(µ0) =
N(m0, s2
0
) at time t = 0 and for all t = 1, . . . , T, we update the moments (means and variances) based on
new observations and moments at the previous time point,
wt = s
2
t−1
(σ
2 + s
2
t−1
)
−1
mt = mt−1 + wt(yt − mt−1)
s
2
t = wtσ
2
and the last updated mean mT becomes the flat forecast for t > T. From the expression for mean recursion
above, it is also clear that the local level model actually leads us to simple exponential smoothing. For general
DLMs, the Bayes theorem can be similarly used to motivate a general sequential algorithm that is referred to
as the Kalman Filter.
8.6 Multivariate DLMs and missing data
In many businesses multiple time series are collected in parallel. For example, at Walmart e-commerce we
register the weekly sales from multiple SKUs selling on our site. Given this pattern of data collection, an
interesting question is whether the multiple time series (for a group of items) can be modeled simulataneously
and if these leads to better forecasts than the case where each time series is modeled separately.
We have an obvious answer to the first question by looking at the general form of DLMs discussed above,
yt = Ftxt + t, where t ∼ N(0, σ2
)
xt = xt−1 + δt, where δt ∼ N(0, σ0
2 ).
which indicates that we can replace yt by a vector of sales from multiple items yt = {y1,t, y2,t, . . . , yn,t} and
the fitted process xt by a vector of fitted processes xt = {x1,t, x2,t, . . . , xn,t}. This leads us to multivariate
DLMs which still follow the same general structure of univariate DLMs,
yt = Ftxt + t, where t ∼ N(0, σ2
I)
xt = xt−1 + δt, where δt ∼ N(0,W).
48
and one can still rely on sequential estimation or Kalman filters to get estimates of the underlying processes
xˆt or the fits Ftxˆt!
The answer to the second question depends very much on the application. Multivariate modeling may not
be helpful if the length of the individual time series is large relative to the observational variance σ
2
. On
the other hand, if the amount of history per item is limited or if there are missing segments in the sales of
individual times, then multivariate modeling can lead to substantial improvments by allowing items with
missing data to borrow information from other items which might have data during the same time segment.
As an example, the figure below shows the Walmart.com log-weekly sales for 20 items in the bikes category.
With the amount of missing data in these items, any univariate model will have significant difficulties in
producing meaningful forecasts. With Multivariate DLMs, however, this type of data can be handled with
relative ease as shown in second figure. Here in addition to the forecasts, we also show the imputed log-sales
for the missing segments in the historical time series.
49
The details of the fitting multivariate DLMs will not be covered in this chapter, but the interested reader can
contact us for an internal R package (maintained by the SIMS forecasting team) implementing multivariate
DLMs.
50