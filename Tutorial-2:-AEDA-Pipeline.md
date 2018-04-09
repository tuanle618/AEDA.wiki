In this section we will describe how to deploy a full AEDA pipeline in order to create a final EDA report for a dataset which is stored in a R environment/workspace.

### General `AEDA` Pipeline
For all *analysis* steps (except) the basic data summary following steps should be executed in order to get an *analysis* into the final report:
* `my.task = make*Task()`
* `my.analysis = make*Analysis()`
* `my.report = makeReport(my.analysis)`
