
### Archiving policy explained
Please see details under the MEPS [archive strategy](https://github.com/metno/NWPdocs/wiki/MEPS-dataset#archive-strategy).

### Are historical Yr forecasts available? 
The [MET Nordic forecasts](https://github.com/metno/NWPdocs/wiki/Post-processed-products) are very similar to the ones used on Yr. An archive of the exact forecasts from Yr is not available.

### Fimex: what is it?

Link to [Fimex Homepage](https://wiki.met.no/fimex/start)

### How to cite the datasets

For MEPS, see [these references](MEPS-dataset#references).
For Arome-Arctic, see [these references](AROME-Arctic-dataset#references).
For MET Nordic, see [these references](MET-Nordic-dataset#references).

### The proj4 string is gone! What do I do now?
We will soon remove the proj4 string from the projection information. We encourage you to adapt to using the other projection information available. The projection information is given as follows (example for an arome-arctic file), and from there you can see how to contruct the proj4 string: <br>

    projection_lambert:grid_mapping_name = "lambert_conformal_conic" ;   
    projection_lambert:standard_parallel = 77.5, 77.5 ;   
    projection_lambert:longitude_of_central_meridian = -25. ;   
    projection_lambert:latitude_of_projection_origin = 77.5 ;   
    projection_lambert:earth_radius = 6371000. ;   
    projection_lambert:proj4 = "+proj=lcc +lat_0=77.5 +lon_0=-25 +lat_1=77.5 +lat_2=77.5 +no_defs +R=6.371e+06" ;
A complete example is described [here](https://github.com/metno/NWPdocs/wiki/Examples#creating-a-projection-transformer-object-from-the-cf-standard). <br>
Test files without the proj4-string are available here: https://thredds.met.no/thredds/catalog/metusers/eivinds/noproj4_testfiles/catalog.html <br>
More info and background can be found here: https://pyproj4.github.io/pyproj/latest/build_crs_cf.html and https://cfconventions.org/cf-conventions/cf-conventions.html#appendix-grid-mappings 


### Handling slight change in MEPS grid since 30. January 2023
On 2023-01-30 09:00 the MEPS grid changed slightly due to the production enviroment was moved to new infrastructure. This has no geophysical significance as the change is in order of cm, but might give trouble if you are expecting a constant grid. A workaround to transform the grid to the old one can be:

    import numpy as np
    import xarray as xr
    
    new_grid_file= xr.open_dataset(
        'https://thredds.met.no/thredds/dodsC/meps25epsarchive/2023/01/30/meps_det_2_5km_20230130T09Z.nc'
    )
    old_grid_file = new_grid_file.assign_coords(
        x=np.round(new_grid_file.indexes['x'] + 84.0) - 84.0,
        y=np.round(new_grid_file.indexes['y'] + 17.875) - 17.875
    )


### Model level height: how to calculate?

Some files in e.g. AROME-Arctic full files have parameters on model levels, such as "air_temperature_ml". The height of the model level is usually derived from the parameter "geopotential_ml", but sometimes this parameter might not be available. We explain the procedure [here](Examples/#calculating-model-level-height).

### What data do I want?

First, [determine your data source](https://github.com/metno/NWPdocs/wiki/FAQ#which-product-is-right-for-me): [MEPS](https://github.com/metno/NWPdocs/wiki/MEPS), [Arome-Arctic](https://github.com/metno/NWPdocs/wiki/AROME-Arctic) or [post-processed](https://github.com/metno/NWPdocs/wiki/Post-processed-products). Then, take a look at the available variables and see if any of them matches your purposes.

### What is an ensemble?

Ensemble forecasting is a method used in or within numerical weather prediction. Instead of making a single forecast of the most likely weather, a set (or ensemble) of forecasts is produced. This set of forecasts aims to give an indication of the range of possible future states of the atmosphere [Source: Wikipedia]. MEPS is an ensemble prediction system for the Nordics.

### What are VC files?

VC files are vertical cross-files, which can be extracted as in this [example](Examples#Vertical-cross-files).

### [Which product is right for me?](https://github.com/metno/NWPdocs/wiki#which-product-is-right-for-me)

### Why does MEPS not allow whole file downloading on thredds?

The files are too big. Please extract subsets, e.g. as in this [2D example](Examples#retrieving-a-2d-slice) or this [2D example with _xarray_](Examples#retrieving-a-2d-slice-with-xarray).

### Wind direction obtained from x y wind

In the files you might find wind vectors such as **x_wind_10m**, **y_wind_10m**, but you need wind direction. The following [python script](Examples/#wind-direction-obtained-from-x-y-wind) calculates the local grid rotation (alpha) which may be used to calculate the wind direction.

### What are the height levels for low/medium/high clouds in MEPS?
Low clouds (under 2000m)
Medium clouds (2000m-5000m)
High clouds (over 5000m)






