Welcome to the Data Science R_Workshop Wiki!

# Data Science 
## Descriptive Analysis

— census data  ( info on ppl in US  census.gov )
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

##Data Science  
###Data Collection and Sanitization
> Ref : http://sux13.github.io/DataScienceSpCourseNotes/3_GETDATA/Getting_and_Cleaning_Data_Course_Notes.html

* Reading data from various sources and scraping the Web 

> download.file(url, destfile= "directory/filname.extension", method = "curl")

  read.csv()

  read.xlsx(path, sheetIndex = 1, ...)

  library(XML), doc <- xmlTreeParse(fileUrl, useInternal = TRUE) = loads data\

  xpathSApply(rootNode, "//name", xmlValue)

  library(jsonlite) , data <- toJSON(dataframe, pretty = TRUE)

  dt[,b:=mean(x+w), by=a]

  install.packages("RMySQL") , dbGetQuery(db, "select ... ;")

  library(httr) , myapp = oath_app("app", key = "consumerKey", secret = "consumerSecret")

###Data Summarization
> summary(data.frame) , quantile(variable, na.rm = TRUE, probs = c(0.5, 0.75, 0.9))

> table(data.frame$var1 %in% c("str1", "str2")) = returns a FALSE/TRUE table that counts how many values from the data frame variable contains the specified values in the subsequent vector.

###Data Exploration techniques
> Ref : http://sux13.github.io/DataScienceSpCourseNotes/4_EXDATA/Exploratory_Data_Analysis_Course_Notes.html
* Fast Analytics Principles
* Multi-dimensional Summaries
* Histogram and Scatter-Plot
* Hierarchical Clusters & HeatMaps

 > useful for visualizing high dimensional data, organizes things that are close into groups

 > It is based on pair wise distances from a data frame of x and y values

 > distxy <- dist(dataFrame) ,  hClustering <- hclust(distxy)
* K-means Clustering
 > similar to hierarchical clustering, focuses on finding things that are close together

 > kmeansObj <- kmeans(dataFrame,centers=3)
* Dimension Reduction 
 > map the data to a lower dimensional space such that uninformative variance in the data is discarded

 > e.g. instead of looking at likes/dislikes of 100 movies , we can look at 5 genres of movies 

 > approach orthogonal vectors (each vector explains variability) by PCA, ICA and lower rank matrix by 
     SVD

### Data Reproduction Techniques
Ref : http://sux13.github.io/DataScienceSpCourseNotes/5_REPDATA/Reproducible_Research_Course_Notes.html

* Define The Question
>  Data → Applied Statistics → Theoretical Statistics

> Can I use quantitative characteristics of the emails to classify them as SPAM/HAM?
* Determine the Ideal Data Set
> Descriptive = whole population

> Exploratory = random sample with multiple variables measured

> Inferential = drawing conclusion from a sample for a larger population, so choosing the right population, and carefully/randomly sampled

> Predictive = need training and test data sets from the same population to build a model and classifier

> Causal = (if this is modified, then that happens) experimental data from randomized study

> Mechanistic = data from all components of system that you want to describe
* Obtain The Data
* Clean The Data
* Exploratory Data Analysis

 >  library(kernlab)

 >  data(spam)

 >  set.seed(3435)

 >  trainIndicator = rbinom(4601, size = 1, prob = 0.5)

 >  table(trainIndicator)

 >  trainSpam = spam[trainIndicator == 1, ]

 >  testSpam = spam[trainIndicator == 0, ]

* Statistical Modelling/Prediction
* Interpret and challenge results
  > question → data source → processing → analysis → conclusion
* Synthesize/Write Up and Results
* Organizing Data Analysis

### Statistical Inference techniques
Ref : > http://sux13.github.io/DataScienceSpCourseNotes/6_STATINFERENCE/Statistical_Inference_Course_Notes.html

> generate conclusions about a population from a noisy sample
* Bayesian
> probability estimate for a hypothesis is updated as additional evidence is acquired
* Frequencist
> believes if an experiment is repeated many many times, the resultant percentage of success/something happening defines that population parameter
* General Probability
> when A occurs B can not occur (mutually exclusive , but related) P(AUB) = P(A) + P(B)

> when A and B mutually related , probability of at least one occurs  = P(AUB) = P(A) + P(B) -P(A/\B)

> when A and B mutually independent  :  P(AUB) = P(A) * P(B)

> P(E-total)=∑P(E-part)

> when prob. of an event A depends on prob. of B : P(A∩B) = P(A|B)*P(B)
* Baye's Rule : 
> P(B|A)= P(A|B)P(B) / P(A|B)P(B)+P(A|Bc)P(Bc) , where Bc = corresponding probability of event B, P(Bc)=1−P(B)
* Random Variables
> rbinom(), rnorm(), rgamma(), rpois(), runif()
* discrete  : coin flip, rolling a die, web traffic in a day 
> assign probabilities to every number/value the variable can take

> Bernoulli PMF :  p(x)=(θ)x(1−θ)1−x :  probability of getting k successes out of n trials, given probability of success is p
* continuous : IQ , Stock trend, temp variation, BMI  
> assign probabilities to the range the variable can take.

> PDF : probability that the continuous random variable takes on a specific value
: always ≥ 0 everywhere , ****total area under curve must = 1
** Cumulative Distribution Function (CDF)

** Survival Function

** Quantile

** Independence

** Diagnostic Test

** Likelihood Ratios

** Expected Values/Mean

** Variance

** Binomial Distribution

** Normal Distribution

** Poisson Distribution

** Asymptotics

** Hypothesis Testing

** Resample Inference