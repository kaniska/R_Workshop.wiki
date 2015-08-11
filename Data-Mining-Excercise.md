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

