# How to configure the time series analysis script

## Installing GFA software
GFA doesn't need to be installed. All that requires is the numpy, matplotlib, scipy and optionally the cartopy modules.However, you need to configure the time series data. You have to copy your time series data inside the data/ directory. The time series data should have the next structure:

* data/TimeSeries/txtfile/*.txt     <----- all the txt files with the time series for each station, and the name of the file should be the name of the station.
* data/TimeSeries/station_list.txt  <----- a txt with the name, longitude and latitude for each station.

The time series data inside the txtfile/ directory should have this format:

![Times Series Format](https://cloud.openmailbox.org/index.php/s/L2HaCHciV19Ec35/download)

Each column has to be separated for at least one space. On the other hand, the station_list.txt file, should have this format:

![list format](https://cloud.openmailbox.org/index.php/s/YaOGiWFskcf97Nd/download)

Each column has to be separated for at least one space and the first row is omitted.


Although I understand there are many format types for a time series, for now I only have one function that loads the data. So if you want to keep your own format, you could modify the loadGPS.formatCSN() function (or create another function for load the data).


Also, in data/ directory you can put a file named eq_file.txt. This file have the seismic event that you want to consider for the calculation of the  trajectory model. The format:

![eq_file format](https://cloud.openmailbox.org/index.php/s/44QAhZlwRQnQNf3/download)

Sadly, the first version of this program only the latitude rate is consider. In the future a better way for include the seismic catalog in the calculation of the trajectory model will be implemented. 

## Calculate a general solution for the model

Although is not strictly necessary, it is very helpful to generate a first general solution for the trajectory model for all the stations. This is get by executing the gnss_analysis/general_solution script. This solution use predefine parameters (and the events in eq_file.txt) for all the stations. The results are saved in example_files/general_solution/ directory.

## Select

After the time series data have been correctly formatted, the next thing you do is 

## Plot, rebuild and calculate a vector
![Time Series](https://cloud.openmailbox.org/index.php/s/VIDBvBC9GEpsvn1/download)

GFA provides two ways for build trajectory models. First, the ts_build.py is a simple script that takes a list of parameters for a station and build a new model for it. 

The second way is the ui_buildmodel script. This scripts is a command line user interface for compute, visualize and recompute the trajectory model for a single station. You can run the script until you have a model that satisfied you, the data is automatically save in the select folder.

![IQQE station](https://cloud.openmailbox.org/index.php/s/eBZ8oxdsAyEEsWd/download)

### Tangent vector
The fist way to 

### Fit vector

### Trend Vector
The last way, is use the trend component of the trajectory model but there isn't a straight forward script to extract him yet.

# What is next? The Field Analysis

After you finish to compute all the vectors for your stations, you can use the vectors.txt file for calculate the velocity field and the vorticity or stretching tensor. Sadly, GFA doesn't have yet a user interface for doing this. However in the field analyisis directory you are going to find helper functions and an example script. This example calculate the vorticity field in the southern Andes from a vector file. 

## Results
![Vorticity in the southern Andes](https://cloud.openmailbox.org/index.php/s/YSRwCf2YVKxmPW