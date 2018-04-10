In this section we will describe how to create an exploratory data analysis report with a dataset in R. 
The fast version of our reporting function can analyze a data set which is stored in an R-environment (workspace) or through the [openML R API](https://github.com/openml/openml-r).

### `fastReport()`

#### Code example:

``` r
#load data into workspace
data("iris")
#create the final EDA report
fastReport(data = iris, target = "Species")
```


The ``` fastReport(data, target = NULL, ...) ``` function computes by default a full EDA report containing the reports:

1. Basic Data Summary [always computed]
2. Categorical Data Summary [only computed if at least 1 categorical variable is in the data set]
3. Numerical Data Summary [only computed if at least 1 numerical variable is in the data set]
4. Corellation Analysis [only computed if at least 2 numerical variables are in the data set]
5. Cluster Analysis [only computed if at least 2 numerical variables are in the data set]
6. Multidimensional Scaling Analysis [only computed if at least 2 numerical variables are in the data set]
7. Principal Component Analysis [only computed if at least 3 numerical variables are in the data set]
8. Factor Analysis [only computed if at least 2 numerical variables are in the data set]

As indicated above the function checks the inserted `data` according to its available data types.
This means that, for example if no categorical variable is in the data set, the categorical data summary will not be computed.
Note that with this call all default values for each report object will be used in order to create the final report.

After executing `finishReport(data = iris, target = "Species")` you should see in your current directory a file called 
**MainReport.rmd** and a subdirectory **Data_Report** which stores all reports (1-8). With `rmarkdown::render(MainReport.rmd)` (or open the file and click the "knitr" buttong if you use RStudio) you can create the HTML report. The MainReport.rmd file acts as a root file which calls its childs (in this case all report files 1-8) when rendering the final report. 

<img src="https://github.com/ptl93/AEDA/blob/master/man/tutorial/0_childRMDs.PNG" width="500" height="400" />

If you want to change global settings (e.g add a specific [css styling](https://rmarkdown.rstudio.com/html_document_format.html)) or add text you can change add code/content in the MainReport.rmd file. 
In addition to that the user is able to add content/code or modify the chunk options for the single report files (1-8) as well by simply modifying the single report*.rmd files in the subdirectory, e.g **Data_Report/BasicReport1.rmd**.

### `openMLReport()`

#### Code example:

``` r 
openMLReport(data.id = 61L)
```

The `openMLReport(data.id = integer(1), ...)` needs as input argument and integer value for a data set which is stored in the [openML database](https://docs.openml.org/#dataset-id-and-versions). Just like the `fastReport()` function all report objects (1-8) will be computed, if applicable with the available data types.
The example above creates an EDA report for iris data set from the openML database. Note that the target is already saved within openML and does not need to be specified.

A rendered version of an EDA-report for the iris data set can be found in our tutorial folder: [Iris fastReport EDA-report](https://github.com/ptl93/AEDA/blob/master/man/tutorial/MainReport_tutorial.html)