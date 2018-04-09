Welcome to the AEDA wiki!

# **Description**
The purpose of this R package is to provide a flexible, fast and simple framework to conduct exploratory data analysis to create a final EDA report. It can create a report for a dataset which is stored in an R environment **and** create a report from the [openML R API](https://github.com/openml/openml-r).

[Exploratory Data Analysis](https://en.wikipedia.org/wiki/Exploratory_data_analysis) is an approach to analyze data sets to summarize their main characteristics, often with visual methods.
This process of diving into the data employs a variety of techniques in order to:
1. maximize insight into a dataset
2. uncover underlying structure
3. extract important variables
4. detect outliers and anomalies
5. test underlying assumptions
6. determine optimal factor settings

Hence, EDA is often the first step into data analysis and one important part of a [machine learning pipeline](https://www.oreilly.com/ideas/ideas-on-interpreting-machine-learning). Although specific statistical methods can be used, like creating histograms or box plots, EDA is not a set of techniques or procedures, but rather a "philosophy" of approaches according to the [Engineering Statistics Handbook](https://www.itl.nist.gov/div898/handbook/eda/section1/eda11.htm). 

The package offers several EDA-steps which the user can execute with a few lines of code. Basically we cover univariate non-graphical and graphical method as well as multivariate non-graphical and graphical methods.

Since we want to automate the process of exploratory data analysis, but still want to give the user freedom of choice with selecting the right algorithms for each EDA-step, there are two ways of creating an EDA-report.
* **Fast 1 click** way through a function `fastReport(dataset)` 
* Execution of an **AEDA-Pipeline** from basic data summary until factor analysis, in which the user can modify parameters for each reporting "chunk".

**Besides** the option of a `fastReport()` we included the [openML R API](https://github.com/openml/openml-r) in our package to create an EDA report through the call of `openMLReport()`. Further details will be explained in the tutorials.

# **Tutorial**
The easiest way to start with AEDA is to follow our Tutorial

### **Tutorial**
1) [Create a HTML Report with 1 click](https://github.com/ptl93/AEDA/wiki/Tutorial-1:-fastReport-and-openMLReport)
2) [Deploying an AEDA Pipeline](https://github.com/ptl93/AEDA/wiki/Tutorial-2:-AEDA-Pipeline)

<ol>
<li> <a href="https://github.com/ptl93/AEDA/wiki/Tutorial-1:-fastReport-and-openMLReport" target="_blank">Create a HTML Report with 1 click</a>
<li> <a href="https://github.com/ptl93/AEDA/wiki/Tutorial-2:-AEDA-Pipeline" target="_blank">Deploying an AEDA Pipeline</a>
<ol>
<li> <a href="https://github.com/ptl93/AEDA/wiki/Tutorial-2:-AEDA-Pipeline#basic" target="_blank">Basic Data Summary</a> </li>
<li> <a href="https://github.com/ptl93/AEDA/wiki/Tutorial-2:-AEDA-Pipeline#cat" target="_blank">Categorical Data Summary</a></li>
<li> <a href="https://github.com/ptl93/AEDA/wiki/Tutorial-2:-AEDA-Pipeline#corr" target="_blank">Correlation Analysis</a></li>
<li> <a href="https://github.com/ptl93/AEDA/wiki/Tutorial-2:-AEDA-Pipeline#num" target="_blank">Numerical Data Summary</a></li>
<li> <a href="https://github.com/ptl93/AEDA/wiki/Tutorial-2:-AEDA-Pipeline#clust" target="_blank">Cluster Analysis</a></li>
<li> <a href="https://github.com/ptl93/AEDA/wiki/Tutorial-2:-AEDA-Pipeline#pca" target="_blank">Principal Component Analysis</a></li>
<li> <a href="https://github.com/ptl93/AEDA/wiki/Tutorial-2:-AEDA-Pipeline#mds" target="_blank">Multidimensional Scaling</a></li>
<li> <a href="https://github.com/ptl93/AEDA/wiki/Tutorial-2:-AEDA-Pipeline#fa" target="_blank">Exploratory Factor Analysis</a></li>
</ol>
</ol>


***

# **Coding Stucture**
The following links cover the general coding structure and object declaration for our EDA-pipeline:
* [Conventions](https://github.com/ptl93/AEDA/wiki/Convention)
* [Functions](https://github.com/ptl93/AEDA/wiki/Functions)
* [Objects](https://github.com/ptl93/AEDA/wiki/Objects)
