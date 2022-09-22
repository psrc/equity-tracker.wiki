One measure of accessibility is the average distance someone must travel to access good or services. In equity analysis, average distances can be compared across equity groups. The script [distance_indicator.py](https://github.com/psrc/equity-tracker/blob/main/distance_indicator.py) in this repository provides this measure using a technique described below. 

# Usage
### Virtual Environment
An Anaconda virtual environment is included in this repository to allow for consistent usage across platforms. Before running the script the environment should be installed and activated as follows: 
 - From an Anaconda prompt, change directory to the location of the script
 - `conda env create -f environment.yml`
 - After install is complete: `conda activate equity_tracker`. You should see (equity_tracker) in the prompt. This indicates that the prompt is using all the libraries associated with the virtual environment.

### Elmer Connections
Python connections to Elmer and ElmerGeo databases require an ODBC driver to connect with SQL. To set this up, [download the ODBC Driver 17 here](https://go.microsoft.com/fwlink/?linkid=2200732) and follow the install instructions, selecting all defaults. 

### Input
The script relies on database tables from Elmer, layers from ElmerGeo, and equity geography definitions specific to the Equity Tracker project. Standard geographic data from ElmerGeo includes 2020 Census block group polygons ("blockgrp2020"), HCT station areas ("hct_station_areas"), and parcel centroids ("parcels_urbansim_2018_pts"). Elmer data tables includes quintile equity geography definitions in the table "equity.blockgroup_shares". This file identifies which quintile every block group is in for all equity categories. This file is produced from the [equity_blockgroups.R](https://github.com/psrc/equity-tracker/blob/main/equity_blockgroups.R) script within this repository. Users can specify which year these quintile defintions are used by the script by changing the `equity_quintiles_year` variable at the top of the [distance_indicator.py](https://github.com/psrc/equity-tracker/blob/main/distance_indicator.py) script.

In its current form, the input "parcels_urbansim.txt" is stored on the network at Y:\Equtiy Tracker\access. This will be available as an Elmer table in the future. This file contains total households per parcel in the Soundcast base year of 2018. 


### Script Execution
From the Anaconda prompt within the equity-tracker repository, the script can now be run with `python distance_indicator.py`. Ensure that the equity_tracker conda environment is activated. 


### Output
This script will produce a file in the local working directory titled "distance_indicator.csv." This file provides an average weighted distance (in miles) for 6 equity groups and 6 transit submodes. The table below provides an example of the expected output.

quintile | wt_avg_miles | access_to | aggregation
-- | -- | -- | --
Low | 4.119513 | all_hct | POC
Low Medium | 1.958411 | all_hct | POC
Medium | 1.215736 | all_hct | POC
Medium High | 0.834492 | all_hct | POC
High | 0.642394 | all_hct | POC
-- | -- | -- | --
Low | 7.829277 | commuter_rail | Income
Low Medium | 7.184564 | commuter_rail | Income
Medium | 6.391533 | commuter_rail | Income
Medium High | 6.06432 | commuter_rail | Income
High | 4.691566 | commuter_rail | Income

Results are produced across quintiles of each equity group as follows:
 - People of Color
 - Income
 - Disability
 - Youth
 - Older
 - English Language Proficiency

For each of these groups averages are computed for distances to stations/stops for 6 different types of high-capacity transit:
 - all HCT modes (whichever is nearest)
 - Light Rail
 - Commuter Rail
 - Ferry
 - Passenger Ferry
 - BRT

# Calculation Method
The detailed calculation process can be followed through comments in the [distance_indicator.py](https://github.com/psrc/equity-tracker/blob/main/distance_indicator.py) script, but a brief description is also provided here. 

This script starts by calculating the nearest distance to a transit stop/station for each parcel. This is done iteratively, where each parcel will have its nearest light rail/commuter rail/ferry/etc. stop identified. This occurs relatively quickly. The slowest part of the script is the initial load of parcel and other data. 

Once the nearest parcel is identified and the straight-line distance between each parcel centroid and stop is identified, a weighting procedure is followed. Weights account for multiple households living within a parcel and ensures multi-family properties are fully taken into account. The weight is designed to equally represent all households in the data. This weight comes from base year Urbansim parcel data that includes total households per parcel. Weighted average distance is calculated by multiplying the distance times the number of households, and dividing all of this by the total population in a given area. In this case, the area is defined as the block groups associated with each quintile in an equity group. For example, the quintile representing block groups with the highest concentration of People of Color (quintile labeled "High") might include 20 different block groups. All parcels within those block groups will be assigned an average distance by multiplying household population (in those 20 block groups) times total distance (traveled from each parcel in those 20 block groups), divided by total population (within those 20 block groups). The result is an average for each of the quintiles for each measure and transit submode. 