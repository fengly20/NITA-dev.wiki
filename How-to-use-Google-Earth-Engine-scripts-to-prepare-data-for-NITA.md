We use a set of JavaScript scripts on Earth Engine Code Editor to perform data extraction. Only Landsat Tier 1 surface reflectance products are collected and only pixels marked as clearsky and water from band `pixel_qa` are kept. Two scripts are provided for point data extraction and image stack extraction, respectively. Both scripts follow a similar structure containing 5 sections -- (1) user input section; (2) additional input section; (3) image gathering section; (4) indices computing section; and (5) output section, and the user input section is the only section that requires input data from user, including a Google Earth Engine asset (points or polygon), and time parameters (start year, end year, and etc.). Before you use the scripts to perform data extraction, you need to have your points or polygons stored as an asset on Google Earth Engine platform. This [tutorial](https://github.com/fengly20/NITA-dev/wiki/How-to-upload-shapefile-to-Google-Earth-Engine) will introduce how to upload shapefile to Google Earth Engine. Please note for point data extraction, a column of unique identifiers named `OBJECTID` in the attributes table is strictly needed.   

Refer below sections for the usage of different scripts for points extraction and image stack extraction. 

## Points data extraction 

(1) Click the link to open points data extraction script on Google Earth Engine Code Editor: https://code.earthengine.google.com/ed4879cb42918e1ef3fa97c603764f49

And the script will show up like below: 

![](https://github.com/fengly20/NITA-dev/blob/master/docs/wiki_pics/2.JPG)

(2) In the code editor, find section `0. user inputs`. Sub-section `0.1 points` allows you to change path to your point asset (`OBJECTID` is an must have column in the attributes) and the distance for buffering. Sub-section `0.2 time` allows you to change start time and end time of desired time series data. 

![](https://github.com/fengly20/NITA-dev/blob/master/docs/wiki_pics/3.JPG)

(3) After done with adjusting user input parameters, click `run` bottom located on the upper-right corner of the code editor. If no error message shows up in console, there will be one task generated in `Tasks` tab. Click the `RUN` bottom next to the generated task and adjust as desired in the pop-up window. By default the output file will be saved to the the root folder of connected account's Google Drive. 

![](https://github.com/fengly20/NITA-dev/blob/master/docs/wiki_pics/4.JPG)
  
## Image stack extraction 

(1) Click the link to open points data extraction script on Google Earth Engine Code Editor: https://code.earthengine.google.com/d79afafe3102a5043bdb84e3fd58da41

And the script will show up like below: 

(2) In the code editor, find section `0. user inputs`. Sub-section `0.1 points` allows you to change path to your point asset and the distance for buffering. Sub-section `0.2 time` allows you to change start time and end time of desired time series data. 

(3) After done with adjusting user input parameters, click `run` bottom located on the upper-right corner of the code editor. If no error message shows up in console, there will be several tasks generated in `Tasks` tab. Click the `RUN` bottom next to the generated tasks and adjust as desired in the pop-up window. By default the output files will be saved to the the root folder of connected account's Google Drive. 