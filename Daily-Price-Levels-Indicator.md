![image](https://github.com/cargocultscience/nt-indicators/assets/28972498/b859c8be-db5f-432a-9084-7dcf59f042dd)

## Datafile
The datafile is a simple text file in one of the two formats:
### Single symbol per file format
```
date | levels
yyyy-mm-dd | p1, p2, p3, p4
yyyy-mm-dd | p1, p2, p3, p5, p6, p7
```
* first line (header) of the file will always be ignored
* you may have as many dates as you wish in this file
* you may have as many levels as you wish in this file

### Multiple symbol per file format
```
date | symbol | levels
yyyy-mm-dd | symbol1 | p1, p2, p3, p4
yyyy-mm-dd | symbol2 | p1, p2, p3, p5, p6, p7
```
* first line (header) of the file will always be ignored
* you may have as many dates as you wish in this file
* you may have as many symbols as you wish in this file
* you may have as many levels as you wish in this file

The indicator code will parse your header and determine which version of the file you have.

You may store these files anywhere on your windows computer.  You will need to know the full path (including directory) of the files you wish to use with this indicator.  

You may use any text editor you wish to edit this file however I recommend the free text editor [Notepad++](https://notepad-plus-plus.org/downloads/)

## Download 
Download the latest DailyPriceLevels Zip file from the [Releases](https://github.com/cargocultscience/nt-indicators/releases) section 

## Installation
To install import the DailyPriceLevels.zip file and import the script
![image](https://github.com/cargocultscience/nt-indicators/assets/28972498/e4bbcbed-1acb-417e-8196-321dfaef4aaf)

## Configuration 

![image](https://github.com/cargocultscience/nt-indicators/assets/28972498/5ba783c7-dbed-4133-8f68-2a6a8a842cb1)

### LevelFileName
This needs to be a text file that can be anywhere accessible by your windows machine.
* see [Datafile](#DataFile) for more details

![image](https://github.com/cargocultscience/nt-indicators/assets/28972498/ba7625eb-44c2-44e4-824c-a8491f6802d2)

* a trick to get the full filename and path is to use [Notepad++](https://notepad-plus-plus.org/downloads/).  Right click on the filename tab and select

![image](https://github.com/cargocultscience/nt-indicators/assets/28972498/1dd24b0d-31b5-4985-8b5a-6c7e7ff1a465)

#### Dynamic Filename

Starting with version 1.5.x you can use ```<symbol>``` when specifying the filename in the chart configuration.  The code will replace the ```<symbol>``` section of the filename with the base symbol name of the data series in the chart. 

* For example ```<symbol>_levels.dat``` as configured below will read ```es_levels.dat``` if ES is the underlying data series in your chart. 

![image](https://github.com/cargocultscience/nt-indicators/assets/28972498/16ffa9b4-2111-4101-bef6-57b97a36bc80)

* Doing this allows you to save and load a template for this indicator config.  **This will allow you to essentially never worry about filenames and paths again for all the charts you ever create!**

![image](https://github.com/cargocultscience/nt-indicators/assets/28972498/e4691b2a-c3a0-4703-8f3c-b216f7e73553)

### Data Carry Forward
Often, you will have data for yesterday but not yet for today.  In cases like this it is nice to be able to propagate data for the current day using previous day levels.  Starting with version 1.6.0, this is now possible using the following option

![image](https://github.com/cargocultscience/nt-indicators/assets/28972498/ead75fad-d61e-44f8-8bab-9ecd1e5011f6)

* 1 is the default and will allow for one day of look back 
* 0 will not allow any lookback to occur.  If you are missing data for the day, no lines will be drawn
* there is no limit to the number of days allowed for look back
* lookback will work in market replay mode
* you may give a different line color to data that is carried forward using the option shown

### Other Config Options
* line type options (line width, color, opacity, etc)
* verbose logging - leave this off unless you are curious, or to provide someone helping you with a problem more information.

## SuperDOM
This indicator will also work in the SuperDOM!  Simply right click on the SuperDom and select "Indicators..."

![image](https://github.com/cargocultscience/nt-indicators/assets/28972498/27ce1814-6ef0-4bcc-87bd-a3f876c90d8e)

Configure the indicator in the same way as for your chart.  Once configured the indicator will be displayed in this fashion:

![image](https://github.com/cargocultscience/nt-indicators/assets/28972498/012694cc-e200-4aac-a0f8-ab8c7de5d569)

## Notes
You can add to the text file without reloading the indicator.  This works provided you do not exceed 25 levels.   In the event that you exceed 25 levels you will need to reload the indicator.  The easiest way to do this I have found is hitting 'F5'

## Debugging
If you experience problems check the NT8 log tab.  Here is an example of what you will see if the level file does not exist ![image](https://github.com/cargocultscience/nt-indicators/assets/28972498/148143ed-ac9c-4d33-9c4a-6bd792cc00ce)







