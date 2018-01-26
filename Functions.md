# Introduction
Here I'm proposing functions or the concept of functions with their input arguemnts and their returns values.
A `?` means I'm not sure if we really need this argument or attribute

* [`makeTask`](https://github.com/ptl93/AEDA/wiki/Functions#maketask)
* [`make*Task`](https://github.com/ptl93/AEDA/wiki/Functions#maketask-1)
* [`make*`](https://github.com/ptl93/AEDA/wiki/Functions#make)
* [`make*Report`](https://github.com/ptl93/AEDA/wiki/Functions#makereport)
* [`generate*`](https://github.com/ptl93/AEDA/wiki/Functions#generate)
* [`write*`](https://github.com/ptl93/AEDA/wiki/Functions#write)
* [`finishReport`](https://github.com/ptl93/AEDA/wiki/Functions#finishReport)


## makeTask
**Arguments:**
* `?id` or `?name`:  Just a name for the task. For now I have no idea if we will actually need this argument and attribute.
* `data`: A data object, for now its a dataframe, with the data which should be explored.
* `data.path = getwd()`: A path from where the data is loaded into the rmd-file.
* `data.name`: A name under which the data will be loaded into the rmd-file. We could add a default value.
* `?needed.pkgs = NULL`: Additional packages which need to be loaded. Im almost sure we dont need this as argument.

**Return Value:**  
* [`Task`](https://github.com/ptl93/AEDA/wiki/Objects#task)

## make*Task
Makes a Task of specific type. ?Internally uses makeTask?  
**Arguments:**
* Probably all the arguments from make Task
* `features`: selection of the columns which should be included in the analysis  

Depending on the type:
* `target`: The target of the analysis.
* `method`: The used method of the analysis
* `...`

**Return Value:**
* [`*Task`](https://github.com/ptl93/AEDA/wiki/Objects#task-1)

## make*
Calculates the data for this specific task. Example: makeCorr will calculate the correlation Matrix for given features. I'm not sure if this function needs to be available for users.  
**Arguments:**  
* [`*Task`](https://github.com/ptl93/AEDA/wiki/Objects#task-1)
* `...`

**Return Value:**
* [`*Obj`](https://github.com/ptl93/AEDA/wiki/Objects#obj)

## make*Report
Turns a [`*Obj`](https://github.com/ptl93/AEDA/wiki/Objects#obj) into a [`*Report`](https://github.com/ptl93/AEDA/wiki/Objects#report). It has to contain every needed information to write code into a rmd-file. The [`report.id`](https://github.com/ptl93/AEDA/wiki/Objects#report) is generated here.  
**Arguments:**  
* [`*Obj`](https://github.com/ptl93/AEDA/wiki/Objects#obj)
* `...`

**Return Value:**
* [`*Report`](https://github.com/ptl93/AEDA/wiki/Objects#report)

## generate*
These functions will generate code which will be placed in the rmd-files. This function will probably be called inside the [`make*Report`](https://github.com/ptl93/AEDA/wiki/Functions#makereport) function.  
**Arguments:**  
* [`*Obj`](https://github.com/ptl93/AEDA/wiki/Objects#obj)
* `report.id`: This id comes from the [`make*Report`](https://github.com/ptl93/AEDA/wiki/Functions#makereport) function and is used/needed to access the right information in the rmd-file.
* `...`

**Return Value:**
* [PlotCode](https://github.com/ptl93/AEDA/wiki/Objects#plotcode)

## write*
These functions will use objects and additional information to create rmd-files and or write code inside the rmd-files.  
**Arguments:**
* [`*Report`](https://github.com/ptl93/AEDA/wiki/Objects#report)
* `...`

**Return Value:**
* Returns .rmd-file location.

## finishReport*
This function writes the MainReport.rmd file and corrensponding child rmd files. Finally all .rmd childs are organized into the MainReort.rmd .

**Arguments:**
* [`*Report`](https://github.com/ptl93/AEDA/wiki/Objects#report) - objects
* `sub.dir = "\Data_Report"`
* `save.mode = TRUE`


**Return Value:**
* Returns `NULL`.