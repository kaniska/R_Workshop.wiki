# Data Analysis  (ref : Swirl tutorial)
## basic functionalities :  
Sys.Date() , mean(c(2, 4, 5)) , sum(c(2, 4, 5)) , unique(c(3, 4, 5, 5, 5, 6, 6))
# concise and convenient means of data analysis
## the Split-Apply-Combine strategy for data analysis

### Flags dataset from the UCI Machine Learning Repository.
http://archive.ics.uci.edu/ml/datasets/Flags

## head(flags)
> dim(flags)
[1] 194  30
> class(flags)
[1] "data.frame"

## **The lapply() function takes a list as input, applies a function to each element of the list, then returns a list of the same length as the original one**. 
> Since a data frame is really just a list of vectors (you can see this with as.list(flags)), we can use lapply() to apply the class() function to each column of the flags dataset. Let's see it in action!

cls_list <- lapply(flags, class) ... list of data types for each column.
convert this list into a char vector ...  as.character(cls_list)

## now apply the char vector to the class ... cls_vect <- sapply(flags, class)
> cls_vect
      name   landmass       zone       area population   language   religion 
  "factor"  "integer"  "integer"  "integer"  "integer"  "integer"  "integer" 

## find number of countries with orange flags : sum(flags$orange) [flag-colors have binary values 1/0 ]

## repeat the query for all colors --> 
**flag_colors <- flags[, 11:17] **

Note : , the subsetting command tells R that we want all rows, but only columns 11 through 17
> head(flag_colors)
  red green blue gold white black orange
1   1     1    0    1     1     1      0
2   1     0    0    1     0     1      0

## **lapply(flag_colors, sum) : Great Trick**
$red
[1] 153
$green
[1] 91
## **Use sapply(flag_colors, sum) to return a vector of column sums.**
red  green   blue   gold  white  black orange 
   153     91     99     91    146     52     26
## sapply(flag_colors, mean) 

## **Lets create another subset and find the min and max values** 
for shape type flag_shapes <- flags[, 19:23] , lapply(flag_shapes, range) 
shape_mat <- sapply(flag_shapes, range)
> shape_mat
     circles crosses saltires quarters sunstars
[1,]       0       0        0        0        0
[2,]       4       2        1        4       50

> **Find the length of each type of data.**
unique_vals <- lapply(flags, unique)
sapply(unique_vals, length)

> **Find second elem using custom function **
lapply(unique_vals, function(elem) elem[2])
-----------------------

> Whereas sapply() tries to 'guess' the correct format of the result, vapply() allows you to specify
> it explicitly. If the result doesn't match the format you specify, vapply() will throw an error,
> causing the operation to stop. This can prevent significant problems in your code that might be
> caused by getting unexpected return values from sapply().


> As a data analyst, you'll often wish to split your data up into groups based on the value of some
variable, then apply a function to the members of each group. The next function we'll look at, tapply(), does exactly that.

**Group data by each unique value :  table(flags$landmass)**

> Find the proportion of flags containing an animate image WITHIN each landmass group.
** tapply(flags$animate, flags$landmass, mean)

> Population summary per landmass :
** tapply(flags$population, flags$landmass, summary)

> simulate rolling four six-sided dice: sample(1:6, 4, replace = TRUE) --> 17 10  9  8 20  8 14 16  3 15
** replaces the number after selection , allow repeating the same number

> sample(1:20, 10) --> 3 20  8 14 11  1  2  4  5 13
> sample(LETTERS)

-----------------------------------------
## system functions
> t2 <- as.POSIXlt(Sys.time()) ,  Sys.time() - t1
> t2$min , t4 <- strptime(t3, "%B %d, %Y %H:%M")
> str(unclass(t2)) , months(t1) , quarters(t2)