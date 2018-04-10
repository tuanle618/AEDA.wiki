In this section we will describe how to deploy a full AEDA pipeline in order to create a final EDA report for a dataset which is stored in a R environment/workspace.

### General `AEDA` Pipeline

Our pipeline contains the following report types:
Therefore we provide following functionalites:
1. [**Basic Data Summary**](#basic)
2. [**Categorical Data Summary**](#cat)
2. [**Correlation Analysis**](#corr)
4. [**Numeric Data Summary**](#num)
5. [**Cluster Analysis**](#clust)
6. [**Principal Component Analysis**](#pca)
7. [**Multidimensional Scaling Analysis**](#mds)
8. [**Exploratory Factor Analysis**](#fa)

For all *analysis* steps (except) the basic data summary following steps should be executed in order to get an *analysis* into the final report:
* `analysis.task = make*Task()`
* `analysis.result = make*Analysis()`
* `analysis.report = makeReport(analysis.result)`

#### <a id="basic"></a> 1) Basic Data Summary

In the basic data summary column-types like `integer`, `numeric`, or `character` etc. will be identified and according to each type accumulated. In addition to that the basic data summary contains a missing value summary such as listing column which contains `NAs` with absolute and percentage amount. An example will be display with this code snippet:

``` r ### 1 - Basic Report
##create task:
basic.report.task = makeBasicReportTask(id = "veteran", data = VA, target = "status")
##create the report:
basic.report = makeReport(basic.report.task)

##look into the created infos about the dataset:

#print the task
basic.report.task
#Task: veteran
#Dataset: VA
#Target: status
#Features: stime, status, treat, age, Karn, diag.time, cell, prior
#Observations: 137
#Missing Values: 0

#look into the computed basic summary
#basic.report$basic.data.summary 
basic.report$na.summary
#There are no missing values in the dataset: VA
```
Since the `VA` data set does not contain any missing value, the NA-summary will not be conducted. If there were missing values, a dataframe with a percentage missing for each column will be calculated and 2 plots created. The first plot indicated the index of observations where the values are missing for each column of the data set and the second plot shows the percentage amount of missing values. The `survey` data set, for which we created a ```r AEDA``` pipeline in the examples has quite a lot of missing values. 

``` r 
#example with missing values:
data("survey", package = "MASS")
basic.report.task2 = makeBasicReportTask(id = "students.survey", data = survey, target = "Exer")
basic.report.2 = makeReport(basic.report.task2)
##have a look at the na.df
basic.report.2$na.summary
#In total there are 107 NAs in the dataset: survey 
#   feature num_missing pct_missing
#6    Pulse          45 0.189873418
#10  Height          28 0.118143460
#11     M.I          28 0.118143460
#1      Sex           1 0.004219409
#2   Wr.Hnd           1 0.004219409
#3   NW.Hnd           1 0.004219409
#4    W.Hnd           1 0.004219409
#7     Clap           1 0.004219409
#9    Smoke           1 0.004219409
#5     Fold           0 0.000000000
#8     Exer           0 0.000000000
#12     Age           0 0.000000000
#Printing image object with NAs according to observation index: 
#Printing ggplot object according to number of missing values: 
```
The last two print lines opens the 2 plots mentioned in the "Plots-Section" if you use RStudio, leading to the following images:

