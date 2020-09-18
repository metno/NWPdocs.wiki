This wiki is being changed very often, any missing information or unclear information is welcome as suggestions in the [issues-page](https://github.com/metno/NWPdocs/issues)

# How to access latest weather forecast data from met.no

The weather forecast model output is available as [NetCDF](https://www.unidata.ucar.edu/software/netcdf/) files on https://thredds.met.no/thredds/metno.html and the files follow the [NetCDF/CF conventions](http://cfconventions.org/). This page also documents how to navigate and access the data archived here. This page also documents how to access subsets of these files (So as to not have to download multiple GB of data)

Note also, that all communication to the thredds-server at Met requires a HTTPS connection, any HTTP-request reply with http error code 410: ([410 Gone](https://tools.ietf.org/html/rfc7231#section-6.5.9)). 



## Navigating Thredds

When accesing the [Weather Forecasts](https://thredds.met.no/thredds/metno.html) directory, the following screen greets you:

![image.png](images/weather_forecast_folder.png)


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


# How to read GRIB2 files using Fimex

The WMO has approved the GRIB-format for efficiently transmitting meteorological gridded data, so this is one of the preferred formats for exchanging data between meteorological services. GRIB has been around for some 35 years - since before the Internett and the PC was invented - with minimal changes to the format. 

Being able to read GRIB data yourself, gives you the capacity to access gridded meteorological information from the weather services on the lowest possible level. This can be an advantage if you are looking for a reliable starting point for your data processing chain, which you plan to run with as little interruption as possible for the next decades to come. 

Some basic receipts for installing and running the Fimex software for reading and interpolation GRIB2 files on Ubuntu are readily [available here](grib2fimex). 

