```python
!jupyter nbconvert --to markdown Python.ipynb --output-dir NWPdocs.wiki 
```

    [NbConvertApp] Converting notebook Python.ipynb to markdown
    [NbConvertApp] Support files will be in Python_files/
    [NbConvertApp] Making directory NWPdocs.wiki/Python_files
    [NbConvertApp] Making directory NWPdocs.wiki/Python_files
    [NbConvertApp] Making directory NWPdocs.wiki/Python_files
    [NbConvertApp] Writing 2912 bytes to NWPdocs.wiki/Python.md


Here are examples in Python, which reads data using OPeNDAP
# Using _lower_ level python modules directly
## Retrieving a 2D slice


```python
import netCDF4
import pyproj
import matplotlib.pyplot as plt

filename = "https://thredds.met.no/thredds/dodsC/mepslatest/meps_lagged_6_h_latest_2_5km_latest.nc"
file = netCDF4.Dataset(filename,"r")
print(file.variables["air_temperature_2m"].shape)
timestep = 0
ensemble_member = 0
print(file.variables["air_temperature_2m"][timestep,0,ensemble_member,:,:]);


```

    (62, 1, 30, 1069, 949)
    [[289.38608 289.46323 289.51743 ... 287.76205 287.83383 287.88364]
     [289.44955 289.50375 289.57162 ... 287.82993 287.8973  287.96518]
     [289.45883 289.5311  289.5897  ... 287.91586 287.98764 288.04184]
     ...
     [273.00034 273.02768 273.0638  ... 288.94272 289.30014 289.41293]
     [272.91928 272.9686  273.0096  ... 288.35922 288.7435  288.91537]
     [272.8602  272.89145 272.95053 ... 287.92905 288.24155 288.35434]]


## Finding nearest neighbour and reading timeseries for a lon,lat point


```python
import netCDF4
import pyproj
import numpy as np
import matplotlib.pyplot as plt

filename = "https://thredds.met.no/thredds/dodsC/mepslatest/meps_lagged_6_h_latest_2_5km_latest.nc"
file = netCDF4.Dataset(filename,"r")

lat = 60
lon = 10
proj = pyproj.Proj(file.variables["projection_lambert"].proj4)

# Compute projected coordinates of lat/lon point
X,Y = proj(lon,lat)

# Find nearest neighbour
x = file.variables["x"][:]
y = file.variables["y"][:]

Ix = np.argmin(np.abs(x - X))
Iy = np.argmin(np.abs(y - Y))

times = file.variables["time"][:]
ensemble_member = 0
temperatures = file.variables["air_temperature_2m"][:,0,ensemble_member,Iy,Ix]

plt.plot(times,temperatures);
```


![png](Python_files/Python_4_0.png)


# Using higher-level python module: xarray
## Retrieving a 2D slice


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



![png](Python_files/Python_6_1.png)


## Finding nearest neighbour and reading timeseries for a lon,lat point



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


![png](Python_files/Python_8_0.png)

