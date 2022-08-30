One measure of accessibility is the average distance someone must travel to access good or services. In equity analysis, average distances can be compared across equity groups. The script [distance_indicator.py](https://github.com/psrc/equity-tracker/blob/main/distance_indicator.py) in this repository provides this measure using a technique described below. 

# Usage
To run this script, a conda virtual environment is recommended for consistent library usage and debugging. 

## Install equity_tracker environment

`activate equity_tracker`

Change directory to the location of the script and run:
`python distance_indicator.py`

# Output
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


