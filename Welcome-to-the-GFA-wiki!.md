# Introduction

My name is Vicente Yañez and I'm a geologist. GPS Fiel Analysis (GFA) is a compilation of python's functions that I wrote for my internship in the [Centro Sismológico Nacional](http://www.sismologia.cl/) (CSN) and in my undergraduate thesis (spanish).

The program have the functions to calculate vectors from a gps time series data (from the trajectory model of Bevis & Brown, 2014 or from a simple lineal fitting) and with this, obtain a velocity field that represent the cortical deformation. After, from the velocity field this program include the tools to calculate the velocity tensor, and from this, the vorticity and stretching tensors (from the equation of Davis & Titus, 2011).

# Python Modules requires

GFA depends of Numpy, scipy, matplotlib and optionaly, cartopy.

# Estructure

GFA is divide in two principal sections. The GPS Analysis and the Field Analysis. The first is focus on calculate the velocity vector and the second one, use the output of GPS Analysis to analyze the velocity field from different points of view.

### GPS Analysis
**Classes**
* TimeSeriesControl :
* ModelControl :
* ModeloTrayectoria 

**Functions**
* loadGPS
* lineal_model
* hvsd
* fun_vector


### Field Analysis
**Functions**
* field
* geometry

# Pre-defined scripts

Finally, GFA include various scripts that use the classes and functions . Also, GFA  include various examples with the results of the functions.