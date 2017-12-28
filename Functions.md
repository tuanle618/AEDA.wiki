# Introduction
Here I'm proposing functions or the concept of functions with their input arguemnts and their returns values.
A `?` means I'm not sure if we really need this argument or attribute
## Tasks
### makeTask
Arguments:
* `?id` or `?name`:  Just a name for the task. For now I have no idea if we will actually need this argument and attribute.
* `data`: A data object, for now its a dataframe, with the data which should be explored.
* `data.path = getwd()`: A path from where the data is loaded into the rmd-file.
* `data.name`: A name under which the data will be loaded into the rmd-file. We could add a default value.
* `?needed.pkgs = NULL`: Additional packages which need to be loaded. Im almost sure we dont need this as argument.

Return Value:  
* [`Task`](https://github.com/ptl93/AEDA/wiki/Objects#task)

### make*Task
Makes a Task of specific type. ?Internally uses makeTask?  
Arguments:
* Probably all the arguments from make Task
* `features`: selection of the columns which should be included in the analysis  

Depending on the type:
* `target`: The target of the analysis.
* `method`: The used method of the analysis
* `...`

Return Value:
* [`*Task`](https://github.com/ptl93/AEDA/wiki/Objects#task-1)

### make*
Calculates the data for this specific task. Example: makeCorr will calculate the correlation Matrix for given features. I'm not sure if this function needs to be available for users.  
Arguments:  
* [`*Task`](https://github.com/ptl93/AEDA/wiki/Objects#task-1)
* `...`

Return Value:
* [`*Obj`](https://github.com/ptl93/AEDA/wiki/Objects#obj)
