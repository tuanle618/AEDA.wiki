# Introduction
Here I'm proposing functions or the concept of functions with their input arguemnts and their returns values.
A `?` means I'm not sure if we really need this argument or attribute
## Tasks
### makeTask
Arguments:
* `?id` or `?name`:  Just a name for the task. For now I have no idea if we will actually need this argument and attribute: (see [Task Object](https://github.com/ptl93/AEDA/wiki/Objects#task)).
* `data`: A data object, for now its a dataframe, with the data which should be explored.
* `data.path = getwd()`: A path from where the data is loaded into the rmd-file.
* `data.name`: A name under which the data will be loaded into the rmd-file. We could add a default value.
* `?needed.pkgs = NULL`: Additional packages which need to be loaded. Im almost sure we dont need this as argument.

Return Value:  
* [`Task`](https://github.com/ptl93/AEDA/wiki/Objects#task)
