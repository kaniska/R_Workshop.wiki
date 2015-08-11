## Visulization
### Scatter Plot
* Load data : data(cars)
* head(cars)
>  speed dist
1     4    2
2     4   10
* plot(cars)  ,   plot(cars, xlim = c(10, 15))  , plot(cars, pch = 2)
** plot(cars, main = "My Plot", x = cars$speed, y = cars$dist, xlab = "Speed", ylab = "Stopping Distance", col = 2)
-------------
> require(stats) # for lowess, rpois, rnorm
> plot(cars)
> lines(lowess(cars))

> plot(sin, -pi, 2*pi) # see ?plot.function

> ## Discrete Distribution Plot:
> plot(table(rpois(100, 5)), type = "h", col = "red", lwd = 10,
>      main = "rpois(100, lambda = 5)")

> ## Simple quantiles/ECDF, see ecdf() {library(stats)} for a better one:
> plot(x <- sort(rnorm(47)), type = "s", main = "plot(x, type = \"s\")")
> points(x, cex = .5, col = "dark red")
--------------------

### Box Plot
* boxplot(formula = mpg ~ cyl, data = mtcars)
** hist(mtcars$mpg)