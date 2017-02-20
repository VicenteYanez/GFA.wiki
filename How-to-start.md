# How yo configure the time series analysis script

## Installing GFA software
GFA doesn't need to be installed. All that requires is the numpy, matplotlib, scipy and optionally the cartopy modules.

However, you need to configure the time series data. You have to put your time series data inside the data/ directory. The time series data should have the next structure:

* data/TimeSeries/txtfile/*.txt     <----- all the txt files with the time series for each station, and the name of the file should be the name of the station.
* data/TimeSeries/station_list.txt  <----- a txt with the name, longitude and latitude for each station.

The time series data inside the txtfile/ directory should have this format:

name year day_of_the_year east_displacement north_displacement vertical_displacement east_error north_error vertical_error

Each column have to be separated for at least one space. For other side, the station_list.txt file, should have this format:

name longitude latitude

Each column have to be separated for at least one space and the first row is omitted.


Although I understand that there is many types of format for a time series, for now I only have one function that loads the data in this format. So if you want to keep your own format, you could modify the loadGPS.formatCSN() function (or create another function for load the data).


Also, in data/ directory you can put a file named eq_file.txt. This file have the seismic event that you want to consider for the calculation of the  trajectory model. The format:

latitude_max latitude_min time post_seismic_time

Sadly, for the first version of this program only a latitude rate it is consider. In the future a better way for include the seismic catalog in the calculation of the trajectory model will be implemented. 

## Calculate a general solution for the model

Although is not strictly necessary, it is very helpful to generate a first general solution for the trajectory model for all the station. This is get executing the gnss_analysis/general_solution script.This solution use predefine parameters (and the events in eq_file.txt) for all the station. The results is saved in example_files/general_solution/ directory.

## Select

After the time series data have been correctly formatted, the next thing you do is 

## Plot, rebuild and calculate a vector
![Time Series](https://cloud.openmailbox.org/index.php/s/VIDBvBC9GEpsvn1/download)

### Tangent vector

### Fit vector

# What is next? The Field Analysis

## Results
![Vorticity in the southern Andes](https://cloud.openmailbox.org/index.php/s/YSRwCf2YVKxmPW