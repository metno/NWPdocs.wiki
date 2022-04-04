[Post-processed MET Nordic data](Examples#simple-extraction-of-post-processed-data) <br>
[MEPS with lower level python](Examples#extracting-data-from-meps-through-opendap-using-lower-level-python-modules) <br>
[MEPS with xarray](Examples#using-higher-level-python-modules-xarray) <br>
[Vertical cross files](Vertical-cross-files) <br>
[Calculating model level height](Calculating-model-level-height) <br>

## Prerequisites

For these examples, you need to install the following packages:

```bash
pip install matplotlib netCDF4 numpy pyproj xarray
```

## Simple extraction of post-processed data

Here is an example in python of how to extract and plot weather data from the **MET Nordic Analysis** dataset, more precisely **air temperature** at 2 m height.

### Loading the data

First, find the correct file for the time you are interested in, here 2021/08/01. Checkout [files](https://github.com/metno/NWPdocs/wiki/Post-processed-files) and [data access](https://github.com/metno/NWPdocs/wiki/Data-access) for more information:

```python
import numpy as np
import netCDF4

filename = "https://thredds.met.no/thredds/dodsC/metpparchive/"+\
           "2021/08/01/met_analysis_1_0km_nordic_20210801T12Z.nc"
ncfile   = netCDF4.Dataset(filename)
```

### Checking contents

Next, print the information for the variables available in this netcdf file:

```python

for variable in ncfile.variables:
    print(variable)
```

### Plotting air temperature

Then, the make a plot of a specific variable, extract the grid and the variable data. Choose the timestep for the hour you want, in accordance with the time variable.

```python
import matplotlib.pylab as plt

latitudes   = ncfile.variables["latitude" ][:]
longitudes  = ncfile.variables["longitude"][:]
timestep    = 0
temperature = ncfile.variables["air_temperature_2m"][timestep, :, :]

plt.pcolormesh(longitudes, latitudes, temperature)
plt.show()
```

## Extracting MEPS data through OPeNDAP, using _lower_ level python modules

### Retrieving a 2D slice

For extracting MEPS data, the ensemble member has to be specified in addition to the timestep.

```python
import netCDF4
import pyproj
import matplotlib.pyplot as plt

filename = "https://thredds.met.no/thredds/dodsC/mepslatest/meps_lagged_6_h_latest_2_5km_latest.nc"
ncfile   = netCDF4.Dataset(filename,"r")
print(ncfile.variables["air_temperature_2m"].shape)
timestep        = 0
ensemble_member = 0
print(ncfile.variables["air_temperature_2m"][timestep,0,ensemble_member,:,:]);


```
Output on the screen:

    (62, 1, 30, 1069, 949)
    [[289.16177 289.2067  289.22916 ... 287.5392  287.61978 287.69107]
     [289.16617 289.18863 289.22476 ... 287.6017  287.6779  287.75406]
     [289.13492 289.17984 289.2111  ... 287.65543 287.7228  287.76773]
     ...
     [272.68716 272.7316  272.7814  ... 282.3478  282.57632 282.42838]
     [272.63297 272.6691  272.7184  ... 281.91275 282.11002 282.01138]
     [272.64664 272.64224 272.6735  ... 281.56754 281.68863 281.5226 ]]

The dimensionality of the variable is for (time,z_level,ensemble_members,y,x)

### Finding nearest neighbour and reading timeseries for a lon,lat point

```python
import netCDF4
import pyproj
import numpy as np
import matplotlib.pyplot as plt

filename = "https://thredds.met.no/thredds/dodsC/mepslatest/meps_lagged_6_h_latest_2_5km_latest.nc"
ncfile   = netCDF4.Dataset(filename,"r")

lat = 60
lon = 10
proj = pyproj.Proj(file.variables["projection_lambert"].proj4)

# Compute projected coordinates of lat/lon point
X,Y = proj(lon,lat)

# Find nearest neighbour
x = ncfile.variables["x"][:]
y = ncfile.variables["y"][:]

Ix = np.argmin(np.abs(x - X))
Iy = np.argmin(np.abs(y - Y))

ensemble_member = 0

times        = ncfile.variables["time"][:]
temperatures = ncfile.variables["air_temperature_2m"][:,0,ensemble_member,Iy,Ix]

plt.plot(times,temperatures);
```


![png](Python_files/Python_3_0.png)


## Using higher-level python modules: _xarray_

xarray automatically adds labels to the plots.

### Retrieving a 2D slice


```python
import xarray as xr

filename = "https://thredds.met.no/thredds/dodsC/mepslatest/meps_lagged_6_h_latest_2_5km_latest.nc"
file = xr.open_dataset(filename)
print( file.air_temperature_2m.shape)
timestep = 0
ensemble_member = 0
file.air_temperature_2m.isel(time = timestep,ensemble_member=ensemble_member).plot();


```

    (62, 1, 30, 1069, 949)



![png](Python_files/Python_5_1.png)


### Plotting timeseries for a lon,lat point from its nearest-neighbour on the x y grid


```python
import xarray as xr
import pyproj


filename = "https://thredds.met.no/thredds/dodsC/mepslatest/meps_lagged_6_h_latest_2_5km_latest.nc"
file = xr.open_dataset(filename)
lat = 60
lon = 10
proj = pyproj.Proj(file.projection_lambert.proj4)

# Compute projected coordinates of lat/lon point
X,Y = proj(lon,lat)

# Find nearest neighbour and plot directly
file.air_temperature_2m.sel(x=X,y=Y,method="nearest").isel(ensemble_member=ensemble_member).plot();

```


![png](Python_files/Python_7_0.png)

