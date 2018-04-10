# Introduction
In the following we want to explain our functionalities.  
If you want to conduct the `AEDA`-Pipeline you need to call the first three kind of functions:  
For the sake of clarity we will explain additionally functions, which are called in the main body of the three functions.

* [`make*Task`](https://github.com/ptl93/AEDA/wiki/Functions#maketask)
* [`make*`](https://github.com/ptl93/AEDA/wiki/Functions#make)
* [`make*Report`](https://github.com/ptl93/AEDA/wiki/Functions#make*report)
* [`generate*`](https://github.com/ptl93/AEDA/wiki/Functions#generate)
* [`write*`](https://github.com/ptl93/AEDA/wiki/Functions#write)
* [`finishReport`](https://github.com/ptl93/AEDA/wiki/Functions#finishreport)
* [`fastReport`](https://github.com/ptl93/AEDA/wiki/Functions#fastreport)
* [`openMLReport`](https://github.com/ptl93/AEDA/wiki/Functions#openmlreport)

## make*Task
Makes a Task of specific type. 

**Arguments:**
* `data`: Data set which needs to be analyzed
* `target`: The target of the analysis.

Depending on the type:
* `features`: Selection of the columns which should be included in the analysis  
* `method`: The used method of the analysis
* `...`

**Return Value:**
* [`*Task`](https://github.com/ptl93/AEDA/wiki/Objects#task-1)

## make*
Calculates the data for this specific task. Example: `makeCorr(corr.task)` will calculate the correlation Matrix for given features,  `makePCA(pca.task)` will calculate the PCA and generate ggplot objects in the returned object.

**Arguments:**  
* [`*Task`](https://github.com/ptl93/AEDA/wiki/Objects#task-1)
* `...`

**Return Value:**
* [`*Obj`](https://github.com/ptl93/AEDA/wiki/Objects#obj)

## make*Report / makeReport
Turns a [`*Obj`](https://github.com/ptl93/AEDA/wiki/Objects#obj) into a [`*Report`](https://github.com/ptl93/AEDA/wiki/Objects#report). It has to contain every needed information to write code into a rmd-file. The [`report.id`](https://github.com/ptl93/AEDA/wiki/Objects#report) is generated here.  
Since the package is in development we added a S3-Method, which is similar to all `make*Report()` functions.  
Instead of calling the analysis-specific `make*Report()` function, the user can simply call `makeReport()`.

**Arguments:**  
* [`*Obj`](https://github.com/ptl93/AEDA/wiki/Objects#obj)
* `...`

**Return Value:**
* [`*Report`](https://github.com/ptl93/AEDA/wiki/Objects#report)

## generate*
These functions will generate code which will be placed in the rmd-files. This function will be called inside the [`make*Report`](https://github.com/ptl93/AEDA/wiki/Functions#makereport) function. 

**Arguments:**  
* [`*Obj`](https://github.com/ptl93/AEDA/wiki/Objects#obj)
* `report.id`: This id comes from the [`make*Report`](https://github.com/ptl93/AEDA/wiki/Functions#makereport) function and is used/needed to access the right information in the rmd-file.
* `...`

**Return Value:**
* [PlotCode](https://github.com/ptl93/AEDA/wiki/Objects#plotcode)

## write*Report
These functions will use objects and additional information to create rmd-files and or write code inside the rmd-files. 
The user will not call this functions, since the `finishReport()` function will call the `write*Report`function to the handed report objects to `finishReport()`. 

**Arguments:**
* [`*Report`](https://github.com/ptl93/AEDA/wiki/Objects#report)
* `...`

**Return Value:**
* Returns .rmd-file location.

## finishReport
This function writes the MainReport.rmd file and corrensponding child rmd files. Finally all .rmd childs are organized into the MainReort.rmd .

**Arguments:**
* [`*Report`](https://github.com/ptl93/AEDA/wiki/Objects#report) - objects
* `sub.dir = "\Data_Report"`
* `save.mode = TRUE`

**Return Value:**
* Returns `NULL`.

## fastReport
This function writes the MainReport.rmd file and corrensponding child rmd files directly without conducting the `AEDA`-Pipeline.  
Finally all .rmd childs are organized into the MainReort.rmd .

**Arguments:**
* `data` : data set, which is is stored in R workspace
* `sub.dir = "\Data_Report"`
* `save.mode = TRUE`
* `...` : a list of report objects. By default this functions calls all reports, beginning from basic data summary until exploratory factor analysis, if applicable.

**Return Value:**
* Returns `NULL`.

## openMLReport
This function writes the MainReport.rmd file and corrensponding child rmd files without conducting the `AEDA`-Pipeline. The difference between `openMLReport` and `fastReport` is that the first gets the data from the openML database instead of a data set, which is stored in the current R-workspace.  
Finally all .rmd childs are organized into the MainReort.rmd .

**Arguments:**
* `data.id` : data set id from openML database.
* `sub.dir = "\Data_Report"`
* `save.mode = TRUE`
* `...` : a list of report objects. By default this functions calls all reports, beginning from basic data summary until exploratory factor analysis, if applicable.

**Return Value:**
* Returns `NULL`.