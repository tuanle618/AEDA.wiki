In this section we will describe how to deploy a full AEDA pipeline in order to create a final EDA report for a dataset which is stored in a R environment/workspace.

### General `AEDA` Pipeline

Our pipeline contains the following report types:
Therefore we provide following functionalites:
1. [**Basic Data Summary**](#basic)
2. [**Categorical Data Summary**](#cat)
3. [**Numeric Data Summary**](#num)
4. [**Correlation Analysis**](#corr)
5. [**Cluster Analysis**](#clust)
6. [**Principal Component Analysis**](#pca)
7. [**Multidimensional Scaling Analysis**](#mds)
8. [**Exploratory Factor Analysis**](#fa)
9. [**Create the EDA-Report**](#finish)

For all *analysis* steps (except) the basic data summary following steps should be executed in order to get an *analysis* into the final report:
* `analysis.task = make*Task()`
* `analysis.result = make*Analysis()`
* `analysis.report = makeReport(analysis.result)`

#### 0) Data set
In the following tutorial we will create an EDA report for the data set `VA`provided by the `MASS`-package.

```r 
library(AEDA)
data(VA)
#convert the status column as factor for tutorial
VA$status = as.factor(VA$status)
data.types = getDataType(VA, target = "status")
data.types
#X-Variables: stime, treat, age, Karn, diag.time, cell, prior
#Target: status
#Numeric Variables: stime, age, Karn, diag.time
#Categorical Variables: status, treat, cell, prior
```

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
![na1](https://github.com/ptl93/AEDA/blob/master/man/tutorial/1_basic_NAplot1.png)
![na2](https://github.com/ptl93/AEDA/blob/master/man/tutorial/1_basic_NAPlot2.png)

#### <a id="cat"></a> 2) Categorical Data Summary

In the categorical data summary 1-D frequency tables and 2-D contingency tables for categorical variables will be calculated. In addition to that, the internal function `plotBar()`from our package computes a `ggplot` for all categorical variables. The user is able to modify the `geom_bar()` arguments if wanted in within the task initialized by `makeCatSumTask()`.
For more Information look at `?makeCatSumTask`. <br> 
In this example we will modify the barplots to be <a href="https://www.r-graph-gallery.com/stacked-barplot/" target="_blank">stacked barplots</a>.

```r 
### 2 - Categorical Data Summary
#create task
cat.sum.task = makeCatSumTask(id = "veteran", data = VA, target = "status",
  position = "stack")
#compute analysis
cat.sum = makeCatSum(cat.sum.task)
#create report
cat.sum.report = makeReport(cat.sum)

#look into the created infos about the categorical variables
#e.g 2-D contingecy table
cat.sum.report$cat.sum$contg.list
#[[1]]
#     treat
#status   1   2 Sum
#0        5   4   9
#1       64  64 128
#Sum     69  68 137

#[[2]]
#      cell
#status   1   2   3   4 Sum
#0        4   3   1   1   9
#1       31  45  26  26 128
#Sum     35  48  27  27 137

##....
##....

#[[6]]
#    prior
#cell    0  10 Sum
#1      21  14  35
#2      37  11  48
#3      22   5  27
#4      17  10  27
#Sum    97  40 137

#created plots through provided multiplot function to arrange ggplots into a grid
multiplot(plotlist = cat.sum.report$cat.sum$plot.list, cols = 2L) 
#will display a plot in RStudio plots-panel
```
Leading to the image:
![catsumbarplot](https://github.com/ptl93/AEDA/blob/master/man/tutorial/2_catSum_StackedBarPlot.png)

#### <a id="num"></a> 3) Numeric Data Summary

In the numeric data summary we create a numeric summary data.frame which provides several characteristics for each numeric column. Furthermore for each numeric column a boxplot, histogramm and kernel density plot will be created. In this case we will set a different bin size and alpha for the `geom_histogramm()` function of [ggplot2](http://ggplot2.tidyverse.org/reference/geom_histogram.html). 
In order to get the numeric report the user must run following functions: 

```r 
###3 - Numeric Data Summary
#create task
num.sum.task = makeNumSumTask(id = "veteran", data = VA, target = "status",
  geom.hist.args = list(bins = 25L, alpha = 0.5))
#compute analysis
num.sum = makeNumSum(num.sum.task)
#create report
num.sum.report = makeReport(num.sum)

#look into the created infos about the categorical variables
#numeric summary dataframe 
num.sum.report$num.sum.df
#histogramm, kernel density, boxplot for stime variable
multiplot(plotlist = num.sum.report$num.sum.var$stime[-1], cols = 2L)
#will display a plot in RStudio plots-panel
```
Leading to the image:

![numsumplotVar](https://github.com/ptl93/AEDA/blob/master/man/tutorial/3_numSum_PlotVar.png)

#### <a id="corr"></a> 4) Correlation Analysis
Correlation describes the relationship between two features. Depending on the used method num and ordered features can be used in the analysis. The default option is to use all suitable features, but the user can specify which columns should be included. <br>
The resulting correlation matrix is calculated with the `base::cor`
```r
###4 - Correlation Analysis

#create the task
corr.task = makeCorrTask(id = "veteran", data = VA)
#compute the analysis
corr.result = makeCorr(corr.task)
#create the report
corr.report = makeReport(corr.result)
#default method is "pearson"
corr.report$method
#print the correlation matrix
corr.report$corr.matrix 
```
The correlation report will create a circle shaped correlation plot:
```r
library(GGally)
ggcorr(data = NULL, cor_matrix = corr.report$corr.matrix, 
geom = "circle", nbreaks = 10)
```
![corrplot](https://github.com/ptl93/AEDA/blob/master/man/tutorial/X_corrPlot.png)

#### <a id="clust"></a> 5) Cluster Analysis
Cluster analysis is a unsupervised learning task, which mainly focuses on grouping a set of objects in such a way that objects in the same group (called a cluster) are more similar (in some sense) to each other than to those in other groups (clusters).
Inspired by <a href="http://mlr-org.github.io/mlr-tutorial/devel/html/integrated_learners/index.html#cluster-analysis-9" target="_blank"> mlr's listed clustering algorithms</a> our packages provides following clustering methods:


1. For Hierarchical Clustering:
 + <a href="https://stat.ethz.ch/R-manual/R-devel/library/stats/html/hclust.html" target="_blank">Classical hierarchical clustering</a>
 + <a href="https://www.rdocumentation.org/packages/cluster/versions/2.0.6/topics/agnes" target="_blank">Agglomerative nesting</a>
 + <a href="https://www.rdocumentation.org/packages/cluster/versions/2.0.7/topics/diana" target="_blank">Divisive analysis</a>
 
2. For Partitioning Clustering:
 + <a href="https://www.rdocumentation.org/packages/stats/versions/3.4.3/topics/kmeans" target="_blank">K-nearest-neighbors</a>
 + <a href="https://www.rdocumentation.org/packages/kernlab/versions/0.9-25/topics/kkmeans" target="_blank">Kernel K-means</a>
 + <a href="https://www.rdocumentation.org/packages/cluster/versions/2.0.7/topics/pam" target="_blank">Partioning around medoids</a>
 
3. For Model-Based Clustering:
 + <a href="https://www.rdocumentation.org/packages/dbscan/versions/1.0-0/topics/dbscan" target="_blank">Density-based spatial clustering</a>
 + <a href="https://www.rdocumentation.org/packages/mclust/versions/5.4/topics/Mclust" target="_blank">Model-based clustering</a>

By default in the cluster analysis **k-means** clustering will be computed on the numeric columns of a dataset. 

Since we want use a partition cluster methods as well as model-based cluster algorithm, we can simply 2 cluster reports with following code:

```r 
###5 - Cluster Analysis
#create the first task, default k-means
cluster.task.1 = makeClusterTask(id = "iris", data = iris)
#compute the first analysis
cluster.analysis.1 = makeClusterAnalysis(cluster.task.1)
#create the first report
cluster.report.1 = makeReport(cluster.analysis.1)

#create the second task, model-based clustering 
cluster.task.2 = makeClusterTask(id = "iris", data = iris, method = "cluster.mod")
#compute the second analysis
cluster.analysis.2 = makeClusterAnalysis(cluster.task.2)
#create the second report
cluster.report.2 = makeReport(cluster.analysis.2)

#compare clusters for kmeans and model-based with respect to "stime" and "age" 
p1 = cluster.report.1$cluster.analysis$comb.cluster.list[[1]]$cluster.plot
p2 = cluster.report.2$cluster.analysis$comb.cluster.list[[1]]$cluster.plot

multiplot(plotlist = list(kmeans = p1, modbased = p2), cols = 2L)
#will display a plot in RStudio plots-panel
``` 
Leading to the two cluster plots for the columns `stime` and `age`:
![clusterCompare](https://github.com/ptl93/AEDA/blob/master/man/tutorial/4_clusterCompareMethods.png)

#### <a id="pca"></a> 6) Principal Component Analysis
Principial Component Analysis (PCA) is a dimensionality reduction method that uses an an orthogonal transformation to reduce a large set of (numeric) variables to a small set of (numeric) variables, called principal components, that still contain most of the information of the large set.
In order to conduct a principal component analysis, like before simply create the report with the 3 functions:

```r
###6 - Principal Component Analysis
#create the task
pca.task = makePCATask(id = "veteran", data = VA, target = "status")
#compute the analysis
pca.result = makePCA(pca.task)
#create the report
pca.report = makeReport(pca.result)

#extract standard deviations for each principal component
pca.report$pca.result$pca.result$sdev
#[1] 158.00694  18.66417  10.71397  10.10507

#show scree- and scatterplot:
multiplot(plotlist = list(scree = pca.report$pca.result$plotlist$pca.scree,
  scatter = pca.report$pca.result$plotlist$pca.scatter.1), cols = 2L)
#will display a plot in RStudio plots-panel 
```
Leading to the following image:
![pcaplot](https://github.com/ptl93/AEDA/blob/master/man/tutorial/5_PCAPlot.png)

#### <a id="mds"></a> 7) Multidimensional Scaling Analysis
Multidimensional scaling (MDS) is a visual representation of distances or dissimilarities between sets of objects.
Objects that are more similar (or have shorter distances) are closer together on the graph than objects that are less similar (or have longer distances). 
As well as interpreting dissimilarities as distances on a graph, MDS can also serve as a dimension reduction technique for high-dimensional data.

Our MDS-report provides following MDS algorithms:

1. For Metric Scaling:
 + <a href="https://www.rdocumentation.org/packages/stats/versions/3.4.3/topics/cmdscale" target="_blank">Classical multidimensional scaling</a>
 + <a href="https://www.rdocumentation.org/packages/vegan/versions/2.4-2/topics/wcmdscale" target="_blank">Weighted classical multidimensional scaling</a>
 + <a href="https://cran.r-project.org/web/packages/smacof/vignettes/smacof.pdf" target="_blank">Multidimensional scaling on a symmetric dissimilarity matrix using SMACOF</a>
 
2. For Non-Metric Scaling:
 + <a href="https://www.rdocumentation.org/packages/MASS/versions/7.3-47/topics/isoMDS" target="_blank">Kruskal's Non-metric Multidimensional Scaling</a>
 + <a href="https://www.rdocumentation.org/packages/cluster/versions/2.0.7/topics/pam" target="_blank">Sammon's Non-Linear Mapping</a>

Our default is to call a classical mds with `cmdscale()`. In the following we will call a classical mds and compare it with a non-metric methods like Kruksal's non-metric mds `isoMDS()` :
 
``` r
###7 - Multidimensional Scaling Analysis

#create the first task
mds.task.1 = makeMDSTask(id = "veteran", data = VA)
#compute the first analysis
mds.analysis.1 = makeMDSAnalysis(mds.task.1)
#create the first report
mds.report.1 = makeReport(mds.analysis.1)

#create the second task
mds.task.2 = makeMDSTask(id = "veteran", data = VA, method = "isoMDS")
#compute the second analysis
mds.analysis.2 = makeMDSAnalysis(mds.task.2)
#create the second report
mds.report.2 = makeReport(mds.analysis.2)

#compare the two methods
mds.report.1$mds.analysis$mds.plot
mds.report.2$mds.analysis$mds.plot
``` 
After a first glance the two methods barely differ in the resulting output:
![mds1](https://github.com/ptl93/AEDA/blob/master/man/tutorial/6_classicalMDS.png)
![mds2](https://github.com/ptl93/AEDA/blob/master/man/tutorial/6_isoMDS.png)

#### <a id="fa"></a> 8) Exploratory Factor Analysis

The last report object which we provide in our package is the exploratory factor analysis. We can conduct the the analysis with the 3 function calls again. In the following we will compute a factor analysis with a "varimax" rotation.

```r
###8 - Exploratory Factor Analysis
#create task
fa.task = makeFATask(id = "veteran", data = VA,
  rotate = "varimax", par.vals = list(max.iter = 40L))
#compute analysis
fa.result = makeFA(fa.task)
#create report
fa.report = makeReport(fa.result)

#have a look at the results:
psych::fa.diagram(fa.report$fa.result)
``` 
In this case it might be questionable if the factor analysis makes sense, but since we enable the user to choose between the 8 reports when executing the `AEDA` pipeline, the factor analysis can be excluded as well.
![faplot](https://github.com/ptl93/AEDA/blob/master/man/tutorial/8_FAplot.png)

#### <a id="finish"></a> 9) Create the EDA Report
Until now we have computed several `report*` objects. Now it is time to combine them all in a final report. This can be done via:

```r
###9 - create the final EDA HTML-report
finishReport(basic.report, cat.sum.report, corr.report, num.sum.report,
  cluster.report.1, cluster.report.2, pca.report,
  mds.report.1, mds.report.2, fa.report)
``` 

As a final result you will find a **MainReport.rmd** file in your current working directory. Furthermore a subdirectory **Data_Report/** will be created, which stores all created .rmd files from step 1-8 and the corresponding report-objects, saved as .rds file :

<img src="https://github.com/ptl93/AEDA/blob/master/man/tutorial/pipelineChild.PNG" width="650" height="500" />

To create the final report, simply run ```rmarkdown::render("MainReport.rmd")``` in order to create the final report as HTML file.  
You can find the created report from this tutorial in our repository [here](https://github.com/ptl93/AEDA/blob/master/man/tutorial/MainReport_tutorialPipeline.html).