Welcome to the Data Science R_Workshop wiki!

# Data Science 
##Descriptive Analysis

— cencus data  ( info on ppl in US  census.gov )
— google ngram viewer ( observations over time )

##Exploratory Analysis 

— just shows discovery , but correlation does not imply causation 

##Inferential Analysis 

 — small sample of data affects  large population 
( effect air pollution on population )

##Predictive analysis 

— if X predicts Y that does not mean X causes Y 
— (depends on measuring the right variables)

##Causal Analysis 

— what happens to var X when var Y changes 
( randomized causal trials )

##Data Science Process 
###Data Collection and Sanitization
Ref : http://sux13.github.io/DataScienceSpCourseNotes/3_GETDATA/Getting_and_Cleaning_Data_Course_Notes.html

- Reading data from various sources and scraping the Web 
-- download.file(url, destfile= "directory/filname.extension", method = "curl")
-- read.csv()
-- read.xlsx(path, sheetIndex = 1, ...)
-- library(XML), doc <- xmlTreeParse(fileUrl, useInternal = TRUE) = loads data\
-- xpathSApply(rootNode, "//name", xmlValue)
-- library(jsonlite) , data <- toJSON(dataframe, pretty = TRUE)
-- dt[,b:=mean(x+w), by=a]
-- install.packages("RMySQL") , dbGetQuery(db, "select ... ;")
-- library(httr) , myapp = oath_app("app", key = "consumerKey", secret = "consumerSecret")

###Data Summarization
-- summary(data.frame) , quantile(variable, na.rm = TRUE, probs = c(0.5, 0.75, 0.9))
-- table(data.frame$var1 %in% c("str1", "str2")) = returns a FALSE/TRUE table that counts how many values from the data frame variable contains the specified values in the subsequent vector.

###Data Exploration techniques
Ref : http://sux13.github.io/DataScienceSpCourseNotes/4_EXDATA/Exploratory_Data_Analysis_Course_Notes.html
-- Fast Analytics Principles
-- Multi-dimensional Summaries
-- Histogram and Scatter-Plot
-- Hierarchical Clusters & HeatMaps
  -- useful for visualizing high dimensional data, organizes things that are close into groups
  -- It is based on pair wise distances from a data frame of x and y values
  -- distxy <- dist(dataFrame) ,  hClustering <- hclust(distxy)
-- K-means Clustering
  -- similar to hierarchical clustering, focuses on finding things that are close together
  -- kmeansObj <- kmeans(dataFrame,centers=3)
-- Dimension Reduction 
  -- map the data to a lower dimensional space such that uninformative variance in the data is discarded
  -- e.g. instead of looking at likes/dislikes of 100 movies , we can look at 5 genres of movies 
  -- approach orthogonal vectors (each vector explains variability) by PCA, ICA and lower rank matrix by 
     SVD