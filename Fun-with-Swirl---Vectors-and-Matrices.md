Self-paced tour in Swirl
+ R Shell ::
+ install.packages("swirl")
+ library(swirl)
+ swirl()
+ install_from_swirl("R Programming")

---------

1: Basic Building Blocks      
2: Workspace and Files     
3: Sequences of Numbers       
4: Vectors                 
5: Missing Values             
6: Subsetting Vectors      
7: Matrices and Data Frames   
8: Logic                   
9: Functions                 
10: lapply and sapply       
11: vapply and tapply        
12: Looking at Data         
13: Simulation               
14: Dates and Times         
15: Base Graphics

-----------
## Basic Building Blocks 
- help : info() , quick help :  ?c
- basics : x <- 5 + 7 , 'x gets 5 plus 7'
- create a vector :  z <- c(1.1, 9, 3.14)  ,  z = 1.10 9.00 3.14
- combine vectors : c(z, 555, z) -> 1.10   9.00   3.14 555.00   1.10   9.00   3.14
- numerical operations
-- z * 2 + 100  ->  102.20 118.00 106.28
-- z * c(2, 2, 2) + c(100, 100, 100)
-- my_sqrt <- sqrt(z - 1) => 0.3162278 2.8284271 1.4628739

| When given two vectors of the same length, R simply performs the specified
| arithmetic operation (`+`, `-`, `*`, etc.) element-by-element. If the vectors
| are of different lengths, R 'recycles' the shorter vector until it is the same
| length as the longer vector.

* c(1, 2, 3, 4) + c(0, 10)  =>  1 12  3 14
* c(1, 2, 3, 4) + c(0, 10, 100) => 1  12 103   4 
** warning : longer object length is not a multiple of shorter object length

## Workspace and Files 
+ getwd()
+ check function :  args(list.files)
+ dir.create("testdir") , file.create("myTest.R") , list.files()
+ file.exists("mytest.R") , file.info() , file.rename("mytest.R","mytest2.R")
+ dir.create(file.path("testdir2","testdir3"),TRUE,TRUE)
+ my_char <- c("My", "name", "is")

## Sequence
+ pi:10  =>  3.141593 4.141593 .....    same as seq(pi,10)
> The result is a vector of real numbers starting with pi (3.142...) and increasing in increments of 1
+ 15:1  =>  15 14 13 12 ....
+ seq(0, 10, by=0.5) => 0.0  0.5  1.0 ... 10.0 (20 elements)
+ seq(5, 10, length=30) => 5.000000  5.172414  5.344828 .... 10.000000 (30 elements)
+ seq_along(my_seq) will create a sequence of ints with the same length as my_seq
+ rep(9, times = 15) , rep(c(0, 1, 2), times = 10)

## Vectors

+ atomic vector (same type) , list (multiple types)
++ ints <- sample(10) ,  which(ints < 2) , ints <= 2 , all(ints > 0) , any(ints == 10)
++ tf <- num_vect < 1
+ concatenation :  my_name <- c("my name is", "Mandal") , paste(1:3, c("X", "Y", "Z"), sep = "")
++ **paste(LETTERS, 1:4, sep = "-")** , x <- c(44, NA, 5, NA)
++ a vector containing 1000 | draws from a standard normal distribution with y <- rnorm(1000)
++ **my_data <- sample(c(y, z), 100)**
` my_data`
  `[1]          NA  0.47760567          NA          NA  0.60596908          NA`
  `[7] -0.01895943 -0.11687808          NA          NA          NA  1.18797244  ......`
 * my_na <- is.na(my_data) , sum(my_na)
> | The trick is to recognize that underneath the surface, R represents TRUE as the
> | number 1 and FALSE as the number 0. Therefore, if we take the sum of a bunch of
> | TRUEs and FALSEs, we get the total number of TRUEs.
+ subset of vector :  x[1:10]
+ find only valid x values :  **y <- x[!is.na(x)]** , only positive values : **y[y > 0]**  OR  **x[!is.na(x) & x > 0]**
++ find 3rd, 5th, and 7th elements of x :  x[c(3, 5, 7)]
++ all elements except 2nd and 10th : x[c(-2, -10)] , x[-c(2, 10)]
++ create a numeric vector with three named elements using vect <- c(foo = 11, bar= 2, norf = NA)
++ dynamically add the names to vector elems : vect2 <- c(11, 2, NA) , names(vect2) <- c("foo", "bar", "norf")
++ check if identical : identical(vect, vect2) , find : vect["bar"]
++ vector of booleans : TRUE | c(TRUE, FALSE, FALSE).

## Matrices and Data Frames
 
+ **set the dimension of a vector** dim(my_vector) <- c(4, 5) 
+ we have converted the vector into MATRIX :  class(my_vector) => matrix
+ my_matrix2 <- matrix(1:20, nrow=4, ncol=5) 
+ convert data type to strings : patients <- c("Bill", "Gina", "Kelly", "Sean") , cbind(patients, my_matrix)  [implicit coercion]  ... but we lose data integrity 
+ my_data <- data.frame(patients, my_matrix) ... multiple types are stored ...
`|  patients X1 X2 X3 X4 X5`
`|  1     Bill  1  5  9 13 17`
`|  2     Gina  2  6 10 14 18`
`|  3    Kelly  3  7 11 15 19`
`|  4     Sean  4  8 12 16 20`
+ let the strings be used only as col names
++ cnames <- c("patient", "age", "weight", "bp", "rating", "test") , colnames(my_data) <- cnames
 