# Objects
## Task
Attributes:
* `?id` or `?name`: An ID or name which describes the Task
* `data.env`: The enviroment where the data "lives"
* `data.name`: A name under which the data will be loaded into the rmd-file. We could add a default.
* `data.path`: A path from where the data is loaded into the rmd-file.
* `data.size`: The number of rows of the data.
* `needed.pkgs`: Packages which need to be loaded in the rmd-file
* `missing.values`: How many `NA` are in the data.

## *Task
It inherits all attributes from Task. The astrix `*` is probably a shorter version of the `type` attribute.  
Additional attributes are:
* `type`: The type of this task. Example: `"Correlation"`, `"PCA"`,...
* `features`: The data types of the selected columns, including the columns themself.

Some more attributes which probably depends on the type of the task:  
* `target`: The target feature
* `method`: The method with which the task should be processed.
* `...`

## *Obj
The astrix `*` is probably a shorter version of the `type` attribute (from the Task). Since this is not a real Task anymore I would not let inherit from this object. Instead make a new object which simply keeps the same information as the task. There are two possibilities:
1. Nest the task object in the new one
2. Extend the task by the additional values and return this as new object

I would prefer the **second** option

New attributes:
* the calculated data: I do not know how big this can be. But if it gets too big then it would be a good option to encapsulate the results in a new enviroment. Doing so we dont have to worry about R creating to often redundant big objects in memory. But keep in mind we have to save the information we need to save and load this enviroment into the rmd-file.

## *Report
The astrix `*` is probably a shorter version of the `type` attribute (from the Task). Again dont let this object inherit from its predecessor. Simply add the new information and make new object.
New attributes:
* `report.id`: This ID will be used as variable name in the rmd-file to load the *Obj. For now I think a simple ID generation function will do the job.
* `rmd.code`: Code (as string) which will be writen into the rmd-file. Since this is more or less static code: use the `report.id` as variable name to access the *Obj.
* `...`

## PlotCode
* `needed.pkgs`: char vector with all packages needed for the plot code
* `plot.code`: Code for the plot as char vector. Each entry should be one line of code.

