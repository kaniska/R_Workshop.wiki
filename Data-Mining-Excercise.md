## DataSet 
> United States Department of Agriculture's PLANTS Database (http://plants.usda.gov/adv_search.html)

data frame is always rectangular 

> > str(plants) -> find a structure of the data
> > class(plants) [1] "data.frame"  , nrow(plants)  , dim(plants) , object.size(plants)
> >  names(plants) will return a character vector of column

summary(plants) : how each variable is distributed
** integer value ->  displays the minimum, 1st quartile, median, mean, 3rd quartile , maximum
** categorical/factor variable -> how many times each value actually occurs 

**table(plants$Active_Growth_Period)** does not contain NAs whereas **summary(plants$Active_Growth_Period)** contains NAs

> Probability Distribution
** Since the coin is unfair, we must attach specific probabilities values 0 (tails) and 1 (heads) with a fourth argument, prob = c(0.3, 0.7)
** flips <- sample(c(0,1), 100, replace = TRUE, prob = c(0.3, 0.7))
> sum(flips) --> value 72 ( ~70% )

> The Binomial Distribution

** Description
** Density, distribution function, quantile function and random generation for the binomial distribution with parameters size and prob.
** This is conventionally interpreted as the number of ‘successes’ in size trials.
** Usage
**> dbinom(x, size, prob, log = FALSE)**
**> pbinom(q, size, prob, lower.tail = TRUE, log.p = FALSE)**
**> qbinom(p, size, prob, lower.tail = TRUE, log.p = FALSE)**
**> rbinom(n, size, prob)**


* A binomial random variable 
> It represents the number of 'successes' (heads) in a given number of independent 'trials' (coin flips). Therefore, we can generate a single random variable that represents the number of heads in 100 flips of our unfair coin using rbinom(1, size = 100, prob = 0.7). Note that you only specify the probability of 'success' (heads) and NOT the probability of 'failure' (tails)
> rbinom(1, size = 100, prob = 0.7)
[1] 74

> flips2 <- rbinom(100, size = 1, prob = 0.7) | 100 observations, each of size 1
> rnorm(10) will generate 10 random numbers
> rnorm(10, mean = 100, sd = 25) to generate 10 random numbers from a normal distribution with mean 100 and standard deviation 25
> 