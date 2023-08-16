This describes how to go from raw data source to data visualization to put on the website.

***

### 1. **Set up the network folders and subfolders.** (file explorer)
We are organizing the 'Y:\Equity Indicators\tracker-webpage-content' folder into thematic subfolders. They are labeled alphabetically in the order in which they appear in VISION 2050.

_For these next steps you should have permission to write to 'Y:\Equity Indicators' (if you don't have permission, you will be unable to create the necessary subfolders, will receive an error message, and will need to contact Piset._

Within each thematic folder, you will need to create a subfolder for your particular indicator, with the following format: X##-indicator-name. The first part of the folder will include the corresponding letter, then the numbering system will start at 01, and the indicator should be spelled out for clarity with hyphens if it is multiple words (for example, f01-median-income). The indicators will be loosely ordered based on their relevance. Within each of the indicator folders you will need to create two or three subfolders, depending on the indicator/data source:
1. **rda-data**: This subfolder is an intermediate location for the R data files, which will be generated from the 'data-gen' script and loaded/used in the 'vis' script. There will be two .rda files after running the 'data-gen' script - one for creating the map and the other for creating the facet column and facet line charts. 
2. **web-page-html-outputs**: This subfolder is where the HTML versions of the map and 2 charts will be saved. It is necessary to have a separate folder for these outputs so that they can be copied to the website development folder (outside the agency's firewall) after internal review, from which they will directly feed the webpage visuals. 
3. **raw-data** [OPTIONAL]: This subfolder is necessary for _tract-level or external data sets_ that are not available through the agency's Elmer database or accessible through an API. It provides a space to download/save data that may be unique to this project or from a source that requires downloading in the form of CSVs or spreadsheets. This raw data will be loaded into the 'data-gen' script and explored/cleaned as needed.


### 2. **Clone Github repository** (GitHub)
Please navigate to the Equity Tracker (https://github.com/psrc/equity-tracker) Github folder and clone the code to your local directory of choice. Through your file explorer window, set up your directory structure for the code in the correct thematic folder - this requires setting up an indicator folder similar to the one you set up in the Y drive (Y:\Equity Indicators\tracker-webpage-content). _For example, C:\GitHub\equity-tracker\data-visualization\tracker-webpage-content\f-economy\f01-median-income._ This does not require any of the internal folders you created in the Y drive, like 'rda-data' because this is where we will be storing the code. 


### 3. **Copy/rename RMarkdown template scripts** (file explorer)
Within the GitHub\equity-tracker\data-visualization folder, copy the necessary template files to the indicator sub-folder you just created. There are 4 main RMarkdown template scripts to choose from:

* data-gen-pums-template.Rmd 
* data-gen-tract-template.Rmd
* vis-pums-template.Rmd
* vis-tract-template.Rmd

Based on the indicator/data source, you will need to decide which template scripts are most applicable. You will ultimately need to choose one of the 'data-gen' scripts and one of the 'vis' scripts - depending on if the indicator/data source is PUMS (person-based) or at the tract level (location-based). 

When renmaing the scripts, please follow a the subfolder naming system and include the indicator name (for example, f01-data-gen-median-income.Rmd and f01-vis-median-income.Rmd). 


### 4. **Set up RMarkdown files** (RStudio)
Open RStudio and navigate: File > New Project. Select 'Existing Directory' and set to equity-tracker\data-visualization. In RStudio, navigate to your 'data-gen' script and open it.


### 5. **Set up RMarkdown files** (RStudio)
Open RStudio and navigate: File > New Project. Select 'Existing Directory' and set to equity-tracker\data-visualization.  

#### 6. **data-gen script** 
In RStudio, navigate to your 'data-gen' script and open it and start modifying - chunk by chunk. There are 2 purposes to this script: 

1. Become familiar with the data source to understand how the data set is formatted and what information is available. In addition to exploring the data, this code is also included to check for any issues or concerns by generating basic descriptive stats, visualizing the spread of the values, and examining potential outliers.
2. Create the final data sets used to create the visualizations for your indicator. This may require transforming the data (cleaning, aggregating, calculating, pivoting) so that it is in its final version and ready to use in the 'vis' script. 

Please go through the template script, editing information and inputs as necessary - this includes pulling in the raw data, checking/transforming data as needed, and renaming folder paths. It may be easiest to go through the template, running each chunk as you go so that you can edit one step at a time. The templates use an indicator/data source as an example and some of the steps included in the template may not be necessary depending on the format of your data. 

The eventual output of this script will be 2 rda files - one that will help create the map and one that will help create the two facet charts. Once the inputs correspond to your indicator/data source you can run the code (_Ctlr+Alt+R_) and make sure that there are 2 .rda files in the 'Y:\Equity Indicators\X-theme\##-indicator-name\rda-data folder. 