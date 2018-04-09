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
