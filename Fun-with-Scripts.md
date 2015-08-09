Self-paced tour in Swirl
+ R Shell ::
+ install.packages("swirl")
+ library(swirl)
+ swirl()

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

