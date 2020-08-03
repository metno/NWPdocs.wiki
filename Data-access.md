# How to access latest weather forecast data

The weather forecast model output is available as [NetCDF](https://www.unidata.ucar.edu/software/netcdf/) files on https://thredds.met.no/thredds/catalog.html and the files follow the [NetCDF/CF conventions](http://cfconventions.org/). This page documents how to navigate and access the data archived under [Weather Forecasts](https://thredds.met.no/thredds/metno.html). This page also documents how to access subsets of these files (So as to not have to download multiple GB of data)

Note also, that all communication to the thredds-server at Met requires a HTTPS connection, any HTTP-request reply with http error code 410: ([410 Gone](https://tools.ietf.org/html/rfc7231#section-6.5.9)). 



## Navigating Thredds

When accesing the [Weather Forecasts](https://thredds.met.no/thredds/metno.html) directory, the following screen greets you:

![image.png](../images/weather_forecast_folder.png)


For how to access the file itself see [Subsetting](#subsetting)

### MetCoOp Ensemble Prediction System (MEPS)


### MET AROME Arctic


### MET post-processed products


### Other products


### Old forecast products

## Subsetting <a name="subsetting"></a>
Following are some examples of how to access the files from the thredds-server using the [OPeNDAP](https://www.opendap.org/)-protocol. There is also an option to download using a HTTPS-Server, though this is not adviced due to the file sizes involved


### Subsetting using OPeNDAP web access form



### Subsetting using NetCDF libraries
See (Python) 

### Subsetting using Fimex



