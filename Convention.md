# Convention
## Name Convention
Every title describes what the name of a function implies for its functionalaty. An asterix `*` means an arbitrary amount of characters. I propose the following conventions for our project:
* [make* Functions](https://github.com/ptl93/AEDA/wiki/Convention#make-functions)
* [make* Report Functions](https://github.com/ptl93/AEDA/wiki/Convention#makereport-functions)
* [generate* Functions](https://github.com/ptl93/AEDA/wiki/Convention#generate-functions)
* [rmd*Plot Functions](https://github.com/ptl93/AEDA/wiki/Convention#rmdplot-functions)
* [plot* Functions](https://github.com/ptl93/AEDA/wiki/Convention#plot-functions)
* [write* Functions](https://github.com/ptl93/AEDA/wiki/Convention#write-functions)
* [Objects](https://github.com/ptl93/AEDA/wiki/Convention/Convention#objects)
* [finishReport](https://github.com/ptl93/AEDA/wiki/Convention#finishreport)
***
### `make*` Functions
These functions most likely takes a S3-Object and some additional informations as input. They will always return a new S3-Object.

### `make*Report` Functions
These functions are like the normal make functions but should be the last make function before the you use the write function. In addition to the several `make*Report` functions we included a S3-Method `makeReport()`which calls the specific `make*Report()`, for more user-friendliness.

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
### `finishReport`
This function takes as arguments several report objects, which are either created by `make*Report()` or `makeReport()`and eventually create the needed .rmd files for rendering the final EDA report.
