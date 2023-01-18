On this page we present a number of examples for basic data extraction and frequently raised issues. All examples are coded in Python.

[Extracting and plotting a variable](Examples#extracting-and-plotting-a-variable) <br>
[Retrieving a 2D slice](Examples#retrieving-a-2D-slice) <br>
[Retrieving a 2D slice with xarray](Examples#retrieving-a-2D-slice-using-xarray) <br>
[Plotting vertical cross-sections and profiles](Examples#plotting-vertical-cross-sections-and-profiles) <br>
[Wind direction obtained from x y wind](Examples#wind-direction-obtained-from-x-y-wind) <br>
[Calculating model level height](Examples#Calculating-model-level-height) <br>

## Prerequisites

For these examples, you will need to have the following packages installed, e.g. by pip:

```bash
pip install matplotlib netCDF4 numpy pyproj xarray
```

## Extracting and plotting a variable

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

### Checking the content of the NetCDF file:

Next, print the information for the variables available in this netcdf file:




```python
for variable in ncfile.variables:
    print(variable)
```

    ensemble_member
    forecast_reference_time
    projection_lcc
    time
    x
    y
    air_pressure_at_sea_level
    air_temperature_2m
    altitude
    cloud_area_fraction
    integral_of_surface_downwelling_shortwave_flux_in_air_wrt_time
    land_area_fraction
    latitude
    longitude
    precipitation_amount
    relative_humidity_2m
    wind_direction_10m
    wind_speed_10m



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

    /tmp/ipykernel_25126/1695849048.py:8: UserWarning: The input coordinates to pcolormesh are interpreted as cell centers, but are not monotonically increasing or decreasing. This may lead to incorrectly calculated cell edges, in which case, please supply explicit cell edges to pcolormesh.
      plt.pcolormesh(longitudes, latitudes, temperature)



    
![png](Examples_files/Examples_5_1.png)
    


## Retrieving a 2D slice

Here we present an example to extract 2D data through OPeNDAP, using lower level python modules. For extracting MEPS data, in contrast to MET Nordic data, the ensemble member has to be specified in addition to the timestep. We will extract the temperature field at screen level, which is only defined for a single height level, and therefore its spatial dimensions are x and y. 




```python
import netCDF4
import pyproj
import matplotlib.pyplot as plt

filename = "https://thredds.met.no/thredds/dodsC/mepslatest/meps_lagged_6_h_latest_2_5km_latest.nc"
ncfile   = netCDF4.Dataset(filename,"r")
# Print the shape of the dimensions (time,z_level,ensemble_members,y,x)
print(ncfile.variables["air_temperature_2m"].shape)

timestep        = 0
ensemble_member = 0
# Print the 2D-slice to output
print(ncfile.variables["air_temperature_2m"][timestep,0,ensemble_member,:,:]);

```

    (62, 1, 30, 1069, 949)
    [[278.7257  278.7516  278.7472  ... 281.93176 281.92297 281.84583]
     [278.67834 278.68665 278.69104 ... 281.90198 281.8756  281.91858]
     [278.5963  278.5963  278.6046  ... 281.91467 281.8927  281.90198]
     ...
     [254.05334 254.04504 254.02356 ... 257.29016 257.3849  257.21692]
     [254.01477 254.01038 254.00208 ... 256.81604 256.81165 256.69934]
     [254.02795 253.9845  253.98938 ... 256.3849  256.32874 256.1261 ]]


## Retrieving a 2D slice using _xarray_

xarray is a higher level Python module. Among others, it automatically adds labels to the plots.



```python
import xarray as xr

filename = "https://thredds.met.no/thredds/dodsC/mepslatest/meps_lagged_6_h_latest_2_5km_latest.nc"
ncfile = xr.open_dataset(filename)
print(ncfile.air_temperature_2m.shape)
timestep = 0
ensemble_member = 0
ncfile.air_temperature_2m.isel(time = timestep,ensemble_member=ensemble_member).plot();


```

    (62, 1, 30, 1069, 949)



    
![png](Examples_files/Examples_9_1.png)
    


## Creating a projection-Transformer object from the CF-standard
This short example shows how to create Transformers from ESPG:4326 (WGS:84) for two of our projections (Arome Arctic and MEPS).
See the next example for where to find this information from MEPS.


```python
import pyproj

# Define CRS from the cf_variables
crs_MEPS = pyproj.CRS.from_cf(
    {
        "grid_mapping_name": "lambert_conformal_conic",
        "standard_parallel": [63.3, 63.3],
        "longitude_of_central_meridian": 15.0,
        "latitude_of_projection_origin": 63.3,
        "earth_radius": 6371000.0,
    }
)
crs_AA = pyproj.CRS.from_cf(
    {
        "grid_mapping_name": "lambert_conformal_conic",
        "standard_parallel": [77.5, 77.5],
        "longitude_of_central_meridian": -25.0,
        "latitude_of_projection_origin": 77.5,
        "earth_radius": 6371000.0,
    }
)

# Create Transformators with start projection and target projection
proj_MEPS = pyproj.Proj.from_crs("4326", crs_MEPS)
proj_AA = pyproj.Proj.from_crs("4326", crs_AA)

# This can then be used to transform lat lon to the carthesian coordinates in the projections
lat = 69
lon = 18
x_MEPS,y_MEPS = proj_MEPS.transform(lon,lat)
x_AA,y_AA = proj_AA.transform(lon,lat)
print(f"lat={lat},lon={lon} is projected to x={x_MEPS},y={y_MEPS} for MEPS")
print(f"lat={lat},lon={lon} is projected to x={x_AA},y={y_AA} for AA")

```

    lat=69,lon=18 is projected to x=6494946.203717616,y=-2594300.23766366 for MEPS
    lat=69,lon=18 is projected to x=8954720.907351136,y=1689422.3515892928 for AA



## Plotting timeseries for the nearest neighbour of a lon,lat point

In this example we plot a timeseries for a single point, defined by its latitude and longitude. As the data is is stored on the x y grid, one approach is to find the nearest neighbour of our point in lon,lat on the x y grid.





```python
import netCDF4
import pyproj
import numpy as np
import matplotlib.pyplot as plt

filename = "https://thredds.met.no/thredds/dodsC/mepslatest/meps_lagged_6_h_latest_2_5km_latest.nc"
ncfile   = netCDF4.Dataset(filename,"r")

print(ncfile.variables["projection_lambert"])
```

    <class 'netCDF4._netCDF4.Variable'>
    int32 projection_lambert()
        grid_mapping_name: lambert_conformal_conic
        standard_parallel: [63.3 63.3]
        longitude_of_central_meridian: 15.0
        latitude_of_projection_origin: 63.3
        earth_radius: 6371000.0
        proj4: +proj=lcc +lat_0=63.3 +lon_0=15 +lat_1=63.3 +lat_2=63.3 +no_defs +R=6.371e+06
    unlimited dimensions: 
    current shape = ()
    filling off



```python
crs = pyproj.CRS.from_cf(
    {
        "grid_mapping_name": "lambert_conformal_conic",
        "standard_parallel": [63.3, 63.3],
        "longitude_of_central_meridian": 15.0,
        "latitude_of_projection_origin": 63.3,
        "earth_radius": 6371000.0,
    }
)
# Transformer to project from ESPG:4368 (WGS:84) to our lambert_conformal_conic
proj = pyproj.Proj.from_crs("4326", crs)
# Compute projected coordinates of lat/lon point
lat = 60
lon = 10
X,Y = proj.transform(lon,lat)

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


    
![png](Examples_files/Examples_14_0.png)
    


## Plotting timeseries for a lon, lat point using xarray

In this example we plot a timeseries for a single point, defined by its latitude and longitude, now using xarray. As the data is is stored on the x y grid, one approach is to first find the nearest neighbour of our point in lon,lat on the x y grid.



```python
import xarray as xr
import pyproj

filename = "https://thredds.met.no/thredds/dodsC/mepslatest/meps_lagged_6_h_latest_2_5km_latest.nc"
ncfile = xr.open_dataset(filename)
print(ncfile.projection_lambert)

```

    <xarray.DataArray 'projection_lambert' ()>
    [1 values with dtype=int32]
    Attributes:
        grid_mapping_name:              lambert_conformal_conic
        standard_parallel:              [63.3 63.3]
        longitude_of_central_meridian:  15.0
        latitude_of_projection_origin:  63.3
        earth_radius:                   6371000.0
        proj4:                          +proj=lcc +lat_0=63.3 +lon_0=15 +lat_1=63...



```python
crs = pyproj.CRS.from_cf(
    {
        "grid_mapping_name": "lambert_conformal_conic",
        "standard_parallel": [63.3, 63.3],
        "longitude_of_central_meridian": 15.0,
        "latitude_of_projection_origin": 63.3,
        "earth_radius": 6371000.0,
    }
)
# Transformer to project from ESPG:4368 (WGS:84) to our lambert_conformal_conic
proj = pyproj.Proj.from_crs("4326", crs)
# Compute projected coordinates of lat/lon point
lat = 60
lon = 10
X,Y = proj.transform(lon,lat)

# Find nearest neighbour and plot directly
ensemble_member = 0
ncfile.air_temperature_2m.sel(x=X,y=Y,method="nearest").isel(ensemble_member=ensemble_member).plot();

```


    
![png](Examples_files/Examples_17_0.png)
    


## Plotting vertical cross-sections and profiles

This is an example recipe for the **VC-files** provided at thredds. The output will be a cross section with the vertical coordinate as one of the dimensions, or a vertical profile.



```python
import xarray as xr
import matplotlib.pyplot as plt
DS = xr.open_dataset("https://thredds.met.no/thredds/dodsC/meps25epsarchive/"+\
                     "2020/09/29/meps_lagged_6_h_vc_2_5km_20200929T00Z.nc")

# Decode from Latin1 due to æ,ø,å characters and print all vcross
for name in DS.vcross_name.str.decode("latin1"):
    #print(name.values)
    pass

```


```python
# Iterate through the names to search for stations we want
for nvcross, name in enumerate(DS.vcross_name.str.decode("latin1")):
    
    # Convert from 0-sized array to scalar string to make searchable
    scalar = str(name.values)

    # Search with uppercase to prevent case sensitivity
    if "Vadsø".upper() in scalar.upper():
        print(nvcross,scalar)
        
    if "ENZV".upper() in scalar.upper():
        print(nvcross,scalar)
```

    122 ENJS-ENZV
    126 SOLA/STAVANGER - 01415/ENZV
    145 VADSØ - ENVD


It is important to note here that there are two types of vertical cross sections in the file: Route forecasts and vertical soundings:
145 VADSØ - ENVD (note here that ENVD is the ICAO-code of Vadsø airport, so this is not a route forecast) is a vertical "sounding", whilst 122 ENJS-ENZV is a route forecast (Johan Sverdrup to Sola). The difference is seen in the vcross_bnds variable:




```python
# 122 ENJS-ENZV

nvcross = 122

xvals = DS.vcross_bnds.isel(nvcross=nvcross).values
# If not route-forecast, reduce list to scalar
if xvals[0] == xvals[1]:
    xvals = xvals[0]
print(xvals)
```

    [27781 27851]



```python
DS.air_temperature_ml.isel(x=xvals,ensemble_member=0,time=0).plot(y="hybrid")
plt.title("Route ENJS - ENZV")
plt.gca().invert_yaxis()

```


    
![png](Examples_files/Examples_23_0.png)
    



```python
# 145 VADSØ - ENVD
nvcross = 145

xvals = DS.vcross_bnds.isel(nvcross=nvcross).values
# If not route-forecast, reduce list to scalar
if xvals[0] == xvals[1]:
    xvals = xvals[0]
print(xvals)
```

    27874



```python
DS.air_temperature_ml.isel(x=xvals,ensemble_member=0,time=0).plot(y="hybrid")
plt.title("Vertical profile - Vadsø airport - ENVD")
plt.gca().invert_yaxis()
```


    
![png](Examples_files/Examples_25_0.png)
    


## Wind direction obtained from x y wind

In the files you might find wind vectors such as **x_wind_10m**, **y_wind_10m**, but you need the wind direction. The following python script calculates the local grid rotation (alpha) which may be used to calculate the wind direction.


```python
import xarray as xr
import numpy as np
#******************************************************************************
# This routine calculates the local grid rotation (alpha) from input file, 
# and writes to a separate output file.
# Formula:
#   alpha = atan2(dlatykm,dlonykm)*180/pi - 90)
#
# Wind direction relative to Earth (wdir) may later be calculated as follows:
#   wdir = alpha + 90-atan2(v,u)
# where u and v are model wind relative to model grid
#
#******************************************************************************

# In and outfiles
#url = "https://thredds.met.no/thredds/dodsC/mepsoldarchive/meps_det_extracted_2_5km_latest.nc"
infile = "https://thredds.met.no/thredds/dodsC/mepsoldarchive/"+\
         "2016/11/29/meps_subset_2_5km_20161129T00Z.nc"
outfile = "alpha.nc"

def distance(origin, destination):
    """
    (Source: https://stackoverflow.com/questions/19412462/
             getting-distance-between-two-points-based-on-latitude-longitude)

    Calculate the Haversine distance.

    Parameters
    ----------
    origin : tuple of float
        (lat, long)
    destination : tuple of float
        (lat, long)

    Returns
    -------
    distance_in_km : float

    Examples
    --------
    >>> origin = (48.1372, 11.5756)  # Munich
    >>> destination = (52.5186, 13.4083)  # Berlin
    >>> round(distance(origin, destination), 1)
    504.2
    """
    lat1, lon1 = origin
    lat2, lon2 = destination
    radius = 6371  # km

    dlat = np.radians(lat2 - lat1)
    dlon = np.radians(lon2 - lon1)
    a = (np.sin(dlat / 2) * np.sin(dlat / 2) +
         np.cos(np.radians(lat1)) * np.cos(np.radians(lat2)) *
         np.sin(dlon / 2) * np.sin(dlon / 2))
    c = 2 * np.arctan2(np.sqrt(a), np.sqrt(1 - a))
    d = radius * c

    return d

#*****************************************************************************

nc = xr.open_dataset(infile)       

# Variables 
xx = nc.x
yy = nc.y
lat = nc.latitude
lon = nc.longitude
alpha=lat #Target matrix

for j in range(0,yy.size-1):
    for i in range(0,xx.size-1):
        # Prevent out of bounds
        if j==yy.size-1:
            j1=j-1; j2=j
        else:
            j1=j; j2=j+1
        if i==xx.size-1:
            i1=i-1; i2=i
        else:
            i1=i; i2=i+1

        dlatykm=distance([lat[j1,i1],lon[j1,i1]],[lat[j2,i1],lon[j1,i1]])
        dlonykm=distance([lat[j1,i1],lon[j1,i1]],[lat[j1,i1],lon[j2,i1]])

        alpha[j,i]=np.arctan2(dlatykm,dlonykm)*180/np.pi - 90

# Make NetCDF file
rg = NetCDFFile(outfile, "w", format="NETCDF4")
x=rg.createDimension("x",xx.size)
y=rg.createDimension("y",yy.size)
alph=rg.createVariable("alpha","f4",("y","x"))
alph[:]=alpha
rg.close()

```


    ---------------------------------------------------------------------------

    KeyboardInterrupt                         Traceback (most recent call last)

    Cell In[18], line 83
         80 else:
         81     i1=i; i2=i+1
    ---> 83 dlatykm=distance([lat[j1,i1],lon[j1,i1]],[lat[j2,i1],lon[j1,i1]])
         84 dlonykm=distance([lat[j1,i1],lon[j1,i1]],[lat[j1,i1],lon[j2,i1]])
         86 alpha[j,i]=np.arctan2(dlatykm,dlonykm)*180/np.pi - 90


    Cell In[18], line 51, in distance(origin, destination)
         48 radius = 6371  # km
         50 dlat = np.radians(lat2 - lat1)
    ---> 51 dlon = np.radians(lon2 - lon1)
         52 a = (np.sin(dlat / 2) * np.sin(dlat / 2) +
         53      np.cos(np.radians(lat1)) * np.cos(np.radians(lat2)) *
         54      np.sin(dlon / 2) * np.sin(dlon / 2))
         55 c = 2 * np.arctan2(np.sqrt(a), np.sqrt(1 - a))


    File ~/anaconda3/envs/Dokumentasjon/lib/python3.10/site-packages/xarray/core/_typed_ops.py:209, in DataArrayOpsMixin.__sub__(self, other)
        208 def __sub__(self, other):
    --> 209     return self._binary_op(other, operator.sub)


    File ~/anaconda3/envs/Dokumentasjon/lib/python3.10/site-packages/xarray/core/dataarray.py:4358, in DataArray._binary_op(self, other, f, reflexive)
       4354 other_variable = getattr(other, "variable", other)
       4355 other_coords = getattr(other, "coords", None)
       4357 variable = (
    -> 4358     f(self.variable, other_variable)
       4359     if not reflexive
       4360     else f(other_variable, self.variable)
       4361 )
       4362 coords, indexes = self.coords._merge_raw(other_coords, reflexive)
       4363 name = self._result_name(other)


    File ~/anaconda3/envs/Dokumentasjon/lib/python3.10/site-packages/xarray/core/_typed_ops.py:399, in VariableOpsMixin.__sub__(self, other)
        398 def __sub__(self, other):
    --> 399     return self._binary_op(other, operator.sub)


    File ~/anaconda3/envs/Dokumentasjon/lib/python3.10/site-packages/xarray/core/variable.py:2634, in Variable._binary_op(self, other, f, reflexive)
       2632     other_data, self_data, dims = _broadcast_compat_data(other, self)
       2633 else:
    -> 2634     self_data, other_data, dims = _broadcast_compat_data(self, other)
       2635 keep_attrs = _get_keep_attrs(default=False)
       2636 attrs = self._attrs if keep_attrs else None


    File ~/anaconda3/envs/Dokumentasjon/lib/python3.10/site-packages/xarray/core/variable.py:3120, in _broadcast_compat_data(self, other)
       3119 def _broadcast_compat_data(self, other):
    -> 3120     if all(hasattr(other, attr) for attr in ["dims", "data", "shape", "encoding"]):
       3121         # `other` satisfies the necessary Variable API for broadcast_variables
       3122         new_self, new_other = _broadcast_compat_variables(self, other)
       3123         self_data = new_self.data


    File ~/anaconda3/envs/Dokumentasjon/lib/python3.10/site-packages/xarray/core/variable.py:3120, in <genexpr>(.0)
       3119 def _broadcast_compat_data(self, other):
    -> 3120     if all(hasattr(other, attr) for attr in ["dims", "data", "shape", "encoding"]):
       3121         # `other` satisfies the necessary Variable API for broadcast_variables
       3122         new_self, new_other = _broadcast_compat_variables(self, other)
       3123         self_data = new_self.data


    File ~/anaconda3/envs/Dokumentasjon/lib/python3.10/site-packages/xarray/core/variable.py:435, in Variable.data(self)
        433     return self._data
        434 else:
    --> 435     return self.values


    File ~/anaconda3/envs/Dokumentasjon/lib/python3.10/site-packages/xarray/core/variable.py:608, in Variable.values(self)
        605 @property
        606 def values(self):
        607     """The variable's data as a numpy.ndarray"""
    --> 608     return _as_array_or_item(self._data)


    File ~/anaconda3/envs/Dokumentasjon/lib/python3.10/site-packages/xarray/core/variable.py:314, in _as_array_or_item(data)
        300 def _as_array_or_item(data):
        301     """Return the given values as a numpy array, or as an individual item if
        302     it's a 0d datetime64 or timedelta64 array.
        303 
       (...)
        312     TODO: remove this (replace with np.asarray) once these issues are fixed
        313     """
    --> 314     data = np.asarray(data)
        315     if data.ndim == 0:
        316         if data.dtype.kind == "M":


    File ~/anaconda3/envs/Dokumentasjon/lib/python3.10/site-packages/xarray/core/indexing.py:653, in MemoryCachedArray.__array__(self, dtype)
        652 def __array__(self, dtype=None):
    --> 653     self._ensure_cached()
        654     return np.asarray(self.array, dtype=dtype)


    File ~/anaconda3/envs/Dokumentasjon/lib/python3.10/site-packages/xarray/core/indexing.py:650, in MemoryCachedArray._ensure_cached(self)
        648 def _ensure_cached(self):
        649     if not isinstance(self.array, NumpyIndexingAdapter):
    --> 650         self.array = NumpyIndexingAdapter(np.asarray(self.array))


    File ~/anaconda3/envs/Dokumentasjon/lib/python3.10/site-packages/xarray/core/indexing.py:623, in CopyOnWriteArray.__array__(self, dtype)
        622 def __array__(self, dtype=None):
    --> 623     return np.asarray(self.array, dtype=dtype)


    File ~/anaconda3/envs/Dokumentasjon/lib/python3.10/site-packages/xarray/core/indexing.py:524, in LazilyIndexedArray.__array__(self, dtype)
        522 def __array__(self, dtype=None):
        523     array = as_indexable(self.array)
    --> 524     return np.asarray(array[self.key], dtype=None)


    File ~/anaconda3/envs/Dokumentasjon/lib/python3.10/site-packages/xarray/backends/netCDF4_.py:85, in NetCDF4ArrayWrapper.__getitem__(self, key)
         84 def __getitem__(self, key):
    ---> 85     return indexing.explicit_indexing_adapter(
         86         key, self.shape, indexing.IndexingSupport.OUTER, self._getitem
         87     )


    File ~/anaconda3/envs/Dokumentasjon/lib/python3.10/site-packages/xarray/core/indexing.py:815, in explicit_indexing_adapter(key, shape, indexing_support, raw_indexing_method)
        793 """Support explicit indexing by delegating to a raw indexing method.
        794 
        795 Outer and/or vectorized indexers are supported by indexing a second time
       (...)
        812 Indexing result, in the form of a duck numpy-array.
        813 """
        814 raw_key, numpy_indices = decompose_indexer(key, shape, indexing_support)
    --> 815 result = raw_indexing_method(raw_key.tuple)
        816 if numpy_indices.tuple:
        817     # index the loaded np.ndarray
        818     result = NumpyIndexingAdapter(np.asarray(result))[numpy_indices]


    File ~/anaconda3/envs/Dokumentasjon/lib/python3.10/site-packages/xarray/backends/netCDF4_.py:98, in NetCDF4ArrayWrapper._getitem(self, key)
         96     with self.datastore.lock:
         97         original_array = self.get_array(needs_lock=False)
    ---> 98         array = getitem(original_array, key)
         99 except IndexError:
        100     # Catch IndexError in netCDF4 and return a more informative
        101     # error message.  This is most often called when an unsorted
        102     # indexer is used before the data is loaded from disk.
        103     msg = (
        104         "The indexing operation you are attempting to perform "
        105         "is not valid on netCDF4.Variable object. Try loading "
        106         "your data into memory first by calling .load()."
        107     )


    KeyboardInterrupt: 


## Calculating model level height

Some files in e.g. [AROME-Arctic det files](https://thredds.met.no/thredds/dodsC/aromearcticlatest/archive/arome_arctic_det_2_5km_latest.nc.html) have parameters on model levels, such as _"air\_temperature\_ml"_. The height of the model level is usually derived from the parameter _"geopotential\_ml"_, but some times this parameter might not be available. In the following we explain how to calculate this yourselves from other information in the file.

The model level coordinate is a hybrid that follows the ground near bottom, and gradually converts to pressure level coordinates higher in the atmosphere.
The height of each model level depends on place and time (weather). Originally, the matter is made more complicated since the pressure is given on “half-levels” whereas T, u, v and q are on full levels; however, in the NetCDF output all parameters are given on full levels so we avoid this complication.

Pressure on the different model levels is given by p = a0 + b0*ps where a0 and b0 are constants in the NetCDF-file, and ps is surface pressure.
Then one must integrate from ground up, approximately assuming hydrostatic balance (dp/dz = -air density * g).  The approximation of Z may be given by

![\begin{align*} 
Z_k = Z_{k+1} + \frac{R T_k }{g} \cdot \ln \frac{p_{k+1}}{ p_k} 
\end{align*}](https://render.githubusercontent.com/render/math?math=%5Clarge+%5Ctextstyle+%5Cbegin%7Balign%2A%7D%0AZ_k+%3D+Z_%7Bk%2B1%7D+%2B+%5Cfrac%7BR+T_k+%7D%7Bg%7D+%5Ccdot+%5Cln+%5Cfrac%7Bp_%7Bk%2B1%7D%7D%7B+p_k%7D%0A%5Cend%7Balign%2A%7D%0A)

where k is level number, R=287.058 J/kg⋅K (specific gas constant for dry air), T is temperature in Kelvin (really virtual temperature, but T approximately) and p is pressure. The first Z from ground is found by using surface pressure, lowest model level is not surface



```python
import xarray
import numpy as np


opendap_url = "https://thredds.met.no/thredds/dodsC/aromearcticlatest/"+\
              "archive/arome_arctic_det_2_5km_latest.nc"
#Ask for time=0 to make the calculation smaller, height0=0 to remove the 4th dimension
ds = xarray.open_dataset(opendap_url).isel(time=0,height0=0)

# Formula to calculate pressure from hybrid: p(n,k,j,i) = ap(k) + b(k)*ps(n,j,i)"
ap = ds.ap
b = ds.b
surface_pressure = ds.surface_air_pressure

# Note that k = 0 is top of atmosphere (ToA), and k = 64 is surface
pressure_at_k = (ap + (b*surface_pressure))
temperature_at_k = ds.air_temperature_ml
R = 287.058
g = 9.81

height_at_k = xarray.full_like(pressure_at_k, fill_value=0)

max_k = len(height_at_k.hybrid) -1
# Compute the height of the lowest model level
height_at_k.values[max_k,:,:] = (R*temperature_at_k.isel(hybrid=max_k))/g  
height_at_k.values[max_k,:,:] *= np.log(surface_pressure / (pressure_at_k.isel(hybrid = max_k)))

# Loop over the rest of the model levels
for hybrid in range(max_k - 1,-1,-1):
    height_at_k.values[hybrid,:,:] = (R*temperature_at_k.isel(hybrid=hybrid))/g  
    height_at_k.values[hybrid,:,:] *= np.log((pressure_at_k.isel(hybrid = hybrid + 1)) / \
                                             (pressure_at_k.isel(hybrid = hybrid)))
    height_at_k.values[hybrid,:,:] += height_at_k.isel(hybrid=hybrid + 1)
```


```python
height_at_k.isel(hybrid=0).plot()
```




    <matplotlib.collections.QuadMesh at 0x7fcdbec9a4a0>




    
![png](Examples_files/Examples_30_1.png)
    



```python
height_at_k.isel(hybrid=max_k).plot()
```




    <matplotlib.collections.QuadMesh at 0x7fcdbeb57340>




    
![png](Examples_files/Examples_31_1.png)
    

