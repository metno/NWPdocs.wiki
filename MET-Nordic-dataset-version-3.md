**NOTE: Under development**

[[Overview|MET-Nordic-dataset#overview]]<br>
[[Spatial grid|MET-Nordic-dataset#spatial-grid]]<br>
[[Reruns|MET-Nordic-dataset#reruns]]<br>
[[History|MET-Nordic-dataset#history]]<br>
[[Files|MET-Nordic-dataset#files]]<br>
[[Parameters|MET-Nordic-dataset#parameters]]<br>
[[References|MET-Nordic-dataset#references]]<br>
[[More information|MET-Nordic-dataset#more-information]]<br>


## Overview

The MET Nordic datasets are post-processed products that describe: the current and past weather (analyses), and our best estimate of the weather in the future (forecasts). The products integrate output from MetCoOp Ensemble Prediction System (MEPS) as well as measurements from professional stations, citizen stations, and radar. These products are **deterministic**, that is they contain only a single realization of the weather.

**MET Nordic Analysis** is the analysis product, which contains the weather for a given hour.

**MET Nordic Forecast** is the most up-to-date forecast forward in time. Note that the forecast length can vary from 58 to 64 hours, depending on how recent the available model input is. Both datasets are updated every hour as new observations and model fields become available. The datasets cover Norway, Denmark, Sweden, Finland, and part of the Baltic countries.

The forecast fields are used operationally on yr.no.

The current operational stream is based on **Version 3 of the MET Nordic dataset**, which was launched on xxxx.xx.xx.

## Spatial grid

The grid has a spacing of 1km. The coordinate reference system used is Lambert conformal conic and the proj4 string is
```+proj=lcc +lat_0=63 +lon_0=15 +lat_1=63 +lat_2=63 +no_defs +R=6.371e+06```.

## Reruns

This version comes with a number of improvements when compared to the previous version. This includes:

We have occasionally rerun the post-processing back in time to create an archive of historical analyses. The choice and settings of the methods we use is consistent for the entire rerun. The reruns use whatever NWP modelling system was available at the time. The advantage of this rerun archive is that it offers a consistent set of filenames using a consistent domain, despite the fact that there a several different generations of the underlying model throughout the period.

We have made two reruns. **Rerun version 1** contains data from Autumn 2013 to Winter 2018. **Rerun version 2** contains data for Autumn 2013 to Spring 2020. In addition, we archive all operational analyses. This means that the operational archive combined with Rerun version 2 gives a complete archive from Autumn 2013 up until the current time. Note that the rerun and the operational archive may differ for overlapping periods since operational runs are updated with new methodology and also because reruns may have more observations available. In case of significant updates a new rerun will be provided. 

| Time period | Modelling system  |
|-----------|-----------------|
| 2020.02.04 - now | [MEPS (ensemble, 30 members)](https://thredds.met.no/thredds/catalog/meps25epsarchive/catalog.html) |
| 2016.11.08 - 2020.02.03 | [MEPS (ensemble, 10 members)](https://thredds.met.no/thredds/catalog/meps25epsarchive/catalog.html) |
| 2014.01.01 - 2016.11.07 | [MET AROME MetCoOp (deterministic)](https://thredds.met.no/thredds/catalog/aromemetcoopstarc/catalog.html) |
| 2013.09.17 - 2013.12.31 | [MET AROME Norway (deterministic)](https://thredds.met.no/thredds/catalog/aromenorwayarchive/catalog.html) |

## History 

* **MET Nordic archive version 3** released November 2022. Changes relative to version 2:
    * Fixed a bug in short-wave radiation
    * Added long-wave radiation
    * Changed algorithm for estimating precipitation
    * Improved cloud cover analysis
    * Changes to operational system that reduces the number of holes in archive
* **MET Nordic archive version 2** released August 2020. Changes relative to version 1.:
    * Data quality control for precipitation has been significantly improved. A larger number of observations have been used.
    * Fixed minor issues for the other variables.
    * Dataset delivers wind speed and direction, instead of x and y wind, which version 1 provides.
    * Extend the time period covered by the dataset up to December 2019.
* **MET Nordic archive version 1** released June 2019.
* **MET Nordic operational stream** established March 2018.

## Files

The files are organized as follows. The **Latest** folder contains the most recently produced (last 4 days) analyses and forecasts. The **Archive/Operational** folder  contains the analyses and forecasts that were produced operationally at the time. The **Archive/Rerun version 1** folder contains analyses for Autumn 2013 to Winter 2018. The **Archive/Rerun version 2** folder a recently rerun of analyses for Autumn 2013 to Spring 2020.

Filenames are organized as follows:

* [MET post-processed products](https://thredds.met.no/thredds/metno.html)
   * [Latest](https://thredds.met.no/thredds/catalog/metpplatest/catalog.html) Real-time updates and most recent data (latest 4 days). Directory structure:
      * ```met_analysis_1_0km_nordic_latest.nc```
      * ```met_analysis_1_0km_nordic_{timestamp}.nc```
      * ```met_forecast_1_0km_nordic_latest.nc```
      * ```met_forecast_1_0km_nordic_{timestamp}.nc```
   * [Archive](https://thredds.met.no/thredds/metno.html) 
     * [Operational](https://thredds.met.no/thredds/catalog/metpparchive/catalog.html) Real-time products are moved into this directory after 4 days
        * ```{year}/{month}/{day}/met_analysis_1_0km_nordic_{timestamp}.nc```
        * ```{year}/{month}/{day}/met_forecast_1_0km_nordic_{timestamp}.nc```
     * [Rerun_version_2](https://thredds.met.no/thredds/catalog/metpparchivev2/catalog.html) Most recent re-run of past periods. The methods used might not coincide with the current operational methods (i.e. files in _Latest_ and _Archive_ directories might differ from the files in this directory).
        * ```{year}/{month}/{day}/met_analysis_1_0km_nordic_{timestamp}.nc```
     * [Rerun_version_1](https://thredds.met.no/thredds/catalog/metpparchivev1/catalog.html) Old re-run of past periods. The methods used might not coincide with the current operational methods (i.e. files in _Latest_ and _Archive_ directories might differ from the files in this directory). Analyses for every hour are stored, however only the 06Z run of the forecast is stored.
        * ```{year}/{month}/{day}/met_analysis_1_0km_nordic_{timestamp}.nc```
        * ```{year}/{month}/{day}/met_forecast_1_0km_nordic_{timestamp}.nc```

timestamp = {year}{month}{day}T{hour}Z (UTC or Zulu Time Zone), e.g. 20200601T12Z.

Parameters
------------

Here are the variables that are available in the dataset. The starting point is the raw model output at 2.5 km resolution, which is then downscaled to 1km and then in some cases bias-corrected using observations.

|NetCDF name                       | Description
|--------------------------------- | ------------------------------------------------------------------------ |
| air_temperature_2m               | Instantaneous temperature at 2 m. Downscaling from 2.5 km to 1 km using elevation gradient approach. Bias-correction using optimal interpolation observations from Netatmo, WMO-stations from MET and FMI, Bergensværet, Norwegian road authority, and other non-WMO stations in Norway. Forecast correction using a weighted average of recent temperature biases. |
| precipitation_amount | Precipitation accumulated over the hour leading up to the timestamp. Nearest neighbour downscaling. Bias-correction using observations from Netatmo, WMO-stations from MET and FMI, non-WMO stations in Norway, and radar. No forecast correction.|
| wind_speed_10m | 10 minute average speed of wind at 10m. Downscaling using an elevation gradient method |
| wind_direction_10m | 10 minute average direction of wind at 10m. Direction is where wind is from, and 0 indicates wind from North. Downscaling using an elevation gradient method |
| relative_humidity_2m | Instantaneous relative humidity at 2 m. Nearest neighbour. |
| air_pressure_at_sea_level | Instantaneous air pressure reduced to sea level. Nearest neighbour. |
| integral_of_surface_downwelling_shortwave_flux_in_air_wrt_time | The time integral of incoming solar radiation at the surface over the hour leading up to the timestamp. The units are therefore W/m^2 s. Nearest neighbour. |
| integral_of_surface_downwelling_longwave_flux_in_air_wrt_time | The time integral of long wave radiation at the surface over the hour leading up to the timestamp. The units are therefore W/m^2 s. Nearest neighbour. Not yet available in reruns |
| cloud_area_fraction | Fraction of sky covered by cloud. Bias corrected using webcaeras from Luftambulansen. Correction to forecast 3 hours into the future. Nearest neighbour. 

(*) ["integral_of_Y_wrt_X"](https://cfconventions.org/Data/cf-standard-names/28/build/cf-standard-name-table.html) means int Y dX. The data variable should have an axis for X specifying the limits of the integral as bounds. "wrt" means with respect to. The surface called "surface" means the lower boundary of the atmosphere. "shortwave" means shortwave radiation. Downwelling radiation is radiation from above. It does not mean "net downward". Surface downwelling shortwave is the sum of direct and diffuse solar radiation incident on the surface, and is sometimes called "global radiation". When thought of as being incident on a surface, a radiative flux is sometimes called "irradiance". In addition, it is identical with the quantity measured by a cosine-collector light-meter and sometimes called "vector irradiance". In accordance with common usage in geophysical disciplines, "flux" implies per unit area, called "flux density" in physics.

|NetCDF name                       | Description
|--------------------------------- | ------------------------------------------------------------------------ |
| air_temperature_2m               | Instantaneous temperature at 2 m. Downscaling from 2.5 km to 1 km using elevation gradient approach. Bias-correction using optimal interpolation observations from Netatmo, WMO-stations from MET and FMI, Bergensværet, Norwegian road authority, and other non-WMO stations in Norway. Forecast correction using a weighted average of recent temperature biases. |
| precipitation_amount | Precipitation accumulated over the hour leading up to the timestamp. Nearest neighbour downscaling. Bias-correction using observations from Netatmo, WMO-stations from MET and FMI, non-WMO stations in Norway, and radar. No forecast correction.|
| wind_speed_10m | 10 minute average speed of wind at 10m. Downscaling using an elevation gradient method |
| wind_direction_10m | 10 minute average direction of wind at 10m. Direction is where wind is from, and 0 indicates wind from North. Downscaling using an elevation gradient method |
| relative_humidity_2m | Instantaneous relative humidity at 2 m. Nearest neighbour. |
| air_pressure_at_sea_level | Instantaneous air pressure reduced to sea level. Nearest neighbour. |
| integral_of_surface_downwelling_shortwave_flux_in_air_wrt_time | The time integral of incoming solar radiation at the surface over the hour leading up to the timestamp. The units are therefore W/m^2 s. Nearest neighbour. |
| integral_of_surface_downwelling_longwave_flux_in_air_wrt_time | The time integral of long wave radiation at the surface over the hour leading up to the timestamp. The units are therefore W/m^2 s. Nearest neighbour. Not yet available in reruns |
| cloud_area_fraction | Fraction of sky covered by cloud. Nearest neighbour. 

(*) ["integral_of_Y_wrt_X"](https://cfconventions.org/Data/cf-standard-names/28/build/cf-standard-name-table.html) means int Y dX. The data variable should have an axis for X specifying the limits of the integral as bounds. "wrt" means with respect to. The surface called "surface" means the lower boundary of the atmosphere. "shortwave" means shortwave radiation. Downwelling radiation is radiation from above. It does not mean "net downward". Surface downwelling shortwave is the sum of direct and diffuse solar radiation incident on the surface, and is sometimes called "global radiation". When thought of as being incident on a surface, a radiative flux is sometimes called "irradiance". In addition, it is identical with the quantity measured by a cosine-collector light-meter and sometimes called "vector irradiance". In accordance with common usage in geophysical disciplines, "flux" implies per unit area, called "flux density" in physics.

In previous versions of the post-processing chain we used:

|NetCDF name                       | Description
|--------------------------------- | ------------------------------------------------------------------------ |
| x_wind_10m | 10 minute average x-component (relative to the lambert projection) of wind at 10m. Downscaling using an elevation gradient method |
| y_wind_10m | 10 minute average y-component (relative to the lambert projection) of wind at 10m.Downscaling using an elevation gradient method |

## References 

* [Adopting Citizen Observations in Operational Weather Prediction](https://journals.ametsoc.org/view/journals/bams/101/1/bams-d-18-0237.1.xml)
TN Nipen, IA Seierstad, C Lussana, J Kristiansen, Ø Hov
_Bulletin of the American Meteorological Society_ **101** (1), E43-E57
*  [TITAN automatic spatial quality control of meteorological in-situ observations](https://asr.copernicus.org/articles/17/153/2020/)
L Båserud, C Lussana, TN Nipen, IA Seierstad, L Oram, T Aspelien
_Advances in Science and Research_ **17**, 153-163
* [Ensemble-based statistical interpolation with Gaussian anamorphosis for the spatial analysis of precipitation](https://npg.copernicus.org/articles/28/61/2021/)
C Lussana, TN Nipen, IA Seierstad, CA Elo  _Nonlinear Processes in Geophysics_, 2021
* [Spatial interpolation of two‐metre temperature over Norway based on the combination of numerical weather prediction ensembles and in situ observations](https://doi.org/10.1002/qj.3646)
C Lussana, IA Seierstad, TN Nipen, L Cantarello, _Q J R Meteorol Soc._, 2019


More information
----------------
You may find more information in the [open issues](https://github.com/metno/NWPdocs/issues) or [closed issues](https://github.com/metno/NWPdocs/issues?q=is%3Aissue+is%3Aclosed). 

If you want to contact us for something related to the dataset, we encourage you to open an [issue](https://github.com/metno/NWPdocs/issues).

If you want to send us a mail, please put all on cc 

Ivar Seierstad (ivaras[at]met.no)
Thomas Nipen (thomasn[at]met.no)
Cristian Lussana (cristianl[at]met.no)


## History 


![Data layout](images/data_layout.png)

## Improved precipitation analysis

Parameters
------------

Here are the variables that are available in the dataset. The starting point is the raw model output at 2.5 km resolution, which is then downscaled to 1km and then in some cases bias-corrected using observations.
