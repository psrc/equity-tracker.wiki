This describes how to go from raw data source to data visualization to put on the website.

***

### 1. **Set up the network folders and subfolders.** 
We are organizing the 'Y:\Equity Indicators\tracker-webpage-content' folder into thematic subfolders. They are labeled alphabetically in the order in which they appear in VISION 2050.

For these next steps you will need to have permission to write to 'Y:\Equity Indicators' - please check with Piset. If you don't have permission, you will be unable to create the necessary subfolders and will receive an error message ("You need permissions to perform this action"). 

Within each thematic folder, you will need to create a subfolder for your particular indicator, with the following format: ##-indicator-name. The numbering system will start at 01 and the indicator should be spelled out for clarity with hyphens if it is multiple words (for example, 01-median-income). The indicators will be loosely ordered based on their relevance. Within the indicator folders you will need to create two or three subfolders, depending on the indicator/data source:
1. **rda-data**: This subfolder is an intermediate location for the R data files, which will be generated from the 'data-gen' script and used in the 'vis' script. There will be two .rda files after running the 'data-gen' script - one for creating the map and the other for creating the facet column and facet line charts. 
2. **web-page-html-outputs**: This subfolder is where the HTML versions of the map and 2 charts will be saved. It is necessary to have a separate folder for these outputs so that they can be copied to the website development folder (outside the agency's firewall) after internal review, from which they will directly feed the webpage visuals. 
3. **raw-data** [OPTIONAL]: This subfolder is necessary for _tract-level data sets_ that are not available through the agency's Elmer database or accessible through an API. It provides a space to download/save data that may be unique to this project or from a source that requires downloading in the form of CSVs or spreadsheets. 

### 2. **Clone** 
data-visualization