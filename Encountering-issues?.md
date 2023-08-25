On this page we are documenting issues that we've run into while adapting the 'data-gen' and 'vis' scripts to different indicators/data sources. If you are having an issue, you can see if your issue/solution is recorded here. If not, please reach out and we can try to work through the issue.

***
## **data-gen** script
### 1. 

## **vis** script
### 1. `Warning: e_axis_formatter` breaks the plot in RStudio`
This is a warning message you are likely getting when trying to run/knit the 'vis' script. It shouldn't cause any issues - just a warning in RStudio. You can ignore this for now.

### 2. `Adding missing grouping variables...object 'chart' not found`
This is an error message that is not allowing you to run/knit the 'vis' script. It is likely because of the way in which the data frame is formatted. To resolve this issue you will have to return to the 'data-gen' script and check to see how you transformed your data before saving it as an .rda. 