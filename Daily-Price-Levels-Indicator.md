  - [LevelFileName](#levelfilename)
  - [SuperDOM](#superdom)
  - [Other config options](#other-config-options)
  - [Notes](#notes)

# Datafile
The datafile is a simple text file of the following format:
```
date | levels
yyyy-mm-dd | p1, p2, p3, p4
yyyy-mm-dd | p1, p2, p3, p5, p6, p7
```
* first line (header) of the file will always be ignored
* you may have as many dates as you wish in this file
* you may have as many levels as you wish in this file

Because there is no symbol specified in the file:
* saving one file per symbol 
* include the symbol somewhere in the filename (eg for es data es_levels.dat would be a logical filename)

You may store these files anywhere on your windows computer.  You will need to know the full path (including directory) of the files you wish to use with this indicator.  

You may use any text editor you wish to edit this file however I recommend the free text editor [Notepad++](https://notepad-plus-plus.org/downloads/)

# Download 
Download the latest DailyPriceLevels Zip file from the [Releases](nt-indicators/releases) section 

# Installation
To install import the DailyPriceLevels.zip file and import the script
![image](https://github.com/cargocultscience/nt-indicators/assets/28972498/e4bbcbed-1acb-417e-8196-321dfaef4aaf)

# Configuration 
![image](https://github.com/cargocultscience/nt-indicators/assets/28972498/63d68f91-9315-4266-af18-84c5b3088b13)

## LevelFileName
This needs to be a text file that can be anywhere accessible by your windows machine.
* see [Datafile](#DataFile) for more details
![image](https://github.com/cargocultscience/nt-indicators/assets/28972498/6c37af4f-d8d0-4ecb-86d7-8b461e0e467f)
* a trick to get the full filename and path is to use [Notepad++](https://notepad-plus-plus.org/downloads/).  Right clock on the filename tab and select
![image](https://github.com/cargocultscience/nt-indicators/assets/28972498/dac7d407-eeff-493a-ba62-0fec86b3523a)
* **NOTE** starting with version 1.5.x you can use <symbol> when specifying the filename.  The code will replace the <symbol> section of the filename with the base symbol name of the data series in the chart. 
** For example <symbol>_levels.dat as configured below will read es_levels.dat if ES is the underlying data series in your chart. 
** Doing this allows you to save and load a template for this indicator config.  **This will allow you to essentially never worry about filenames and paths again for all the charts you ever create!**




## Other config options

### SuperDOM
This indicator will also work in the SuperDOM!  Simply right click on the SuperDom and select "Indicators..."

![image](https://github.com/cargocultscience/nt-indicators/assets/28972498/27ce1814-6ef0-4bcc-87bd-a3f876c90d8e)

Configure the indicator in the same way as for your chart.  Once configured the indicator will be displayed in this fashion:

![image](https://github.com/cargocultscience/nt-indicators/assets/28972498/012694cc-e200-4aac-a0f8-ab8c7de5d569)

### Other config options
* Level Scale Factor - this was something i experimented with.  The idea was to plot SPY levels on an ES chart using a scale factor.  I have since abandoned this appraoch and favor connecting to ThinkOrSwim for equity data and plotting the values directly in another pane or separate chart.

### Notes
* You can add to the text file without reloading the indicator.  This works provided you do not exceed 25 levels.   In the event that you exceed 25 levels you will need to reload the indicator.  The easiest way to do this I have found is hitting 'F5'
* If you experience problems check the NT8 log tab.  Here is an example of what you will see if the level file does not exist ![image](https://github.com/cargocultscience/nt-indicators/assets/28972498/148143ed-ac9c-4d33-9c4a-6bd792cc00ce)







