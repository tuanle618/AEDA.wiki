# Convention
## Name Convention
Every title describes what the name of a function implies for its functionalaty. An asterix `*` means an arbitrary amount of characters. I propose the following conventions for our project:
* [make* Functions](https://github.com/ptl93/AEDA/wiki/Convention#make-functions)
* [makeReport Function](https://github.com/ptl93/AEDA/wiki/Convention#makereport-functions)
* [generate* Functions](https://github.com/ptl93/AEDA/wiki/Convention#generate-functions)
* [rmd*Plot Functions](https://github.com/ptl93/AEDA/wiki/Convention#rmdplot-functions)
* [plot* Functions](https://github.com/ptl93/AEDA/wiki/Convention#plot-functions)
* [write* Functions](https://github.com/ptl93/AEDA/wiki/Convention#write-functions)
* [Objects](https://github.com/ptl93/AEDA/wiki/Convention/Convention#objects)
* [Final Report](https://github.com/ptl93/AEDA/wiki/Convention#final-report)
***
### `make*` Functions
These functions most likely takes a S3-Object and some additional informations as input. They will always return a new S3-Object.

### `make*Report` Functions
This function takes different analysis' objects, created by make* and returns them as report object for the corresponding analysis type.

***
### `generate*` Functions
These functions will generate code which will be placed in the rmd-files.

***
### `rmd*Plot` Functions
These are plot functions which will be called inside of a rmd-file

***
### `plot*` Functions
These are plot functions which will be called inside of a R-file

***
### `write*` Functions
These functions will use objects and additional information to create rmd-files and or write code inside the rmd-files.

***
### `Objects`
Objects will be named like Functions but starting with a capital letter: `AnExampleObject`

***
### `Final Report`
In our package we provide two ways to create a full EDA report.  

#### Way 1
Conducting an `AEDA`-Pipeline the functions listed above. In general creating a with `make*Task`, computing the result with `make*` and finally the report objects `make*Report`/`makeReport()`. The created report objects are then handed over to `finishReport()`. Since sometimes the user wants to modify some report, like correlation, cluster and numeric, but other reports should be computed with its default values, instead of calling the `AEDA`-Pipeline with `make*Task()`, `make*()`, `makeReport()`, there is a shortcut `create*Report()` for it.

#### Way 2
* `fastReport(data, target, ...)`  : to create a fast report without conducting the `AEDA`-Pipeline.
* `openMLReport(data.id, ...)` : to create a fast report for a data set in the openML database.
