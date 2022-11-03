**NOTE: Under development**

[[Overview|MET-Nordic-dataset#overview]]<br>
[[Historical archive|MET-Nordic-dataset#historical-archive]]<br>
[[Files|MET-Nordic-dataset#files]]<br>
[[Parameters|MET-Nordic-dataset#parameters]]<br>
[[References|MET-Nordic-dataset#references]]<br>
[[More information|MET-Nordic-dataset#more-information]]<br>

## Overview

The MET Nordic dataset consists of post-processed products that (a) describe the current and past weather (analyses), and (b) gives our best estimate of the weather in the future (forecasts). The products integrate output from MetCoOp Ensemble Prediction System (MEPS) as well as measurements from various observational sources, including crowdsourced weather stations. These products are **deterministic**, that is they contain only a single realization of the weather.

**MET Nordic Analysis** is the analysis product, which contains the weather for a given hour. **MET Nordic Forecast** is the most up-to-date forecast forward in time. The forecast length can vary from 58 to 64 hours, depending on how recent the available model input is. Both products are updated every hour as new observations and model fields become available. The dataset covers Norway, Denmark, Sweden, Finland, and part of the Baltic countries (see map on [overview page](https://github.com/metno/NWPdocs/wiki)). The grid has a spacing of 1 km. The coordinate reference system used is Lambert conformal conic and the proj4 string is
```+proj=lcc +lat_0=63 +lon_0=15 +lat_1=63 +lat_2=63 +no_defs +R=6.371e+06```.

The forecast product forms the basis for the forecasts on Yr (https://www.yr.no). Both analyses and forecasts and are freely available for download.

## Available data streams

MET Nordic products are available in real-time and an archive.

Operational analyses and forecasts are archived and made freely available (called the "**operational archive**"). Additionally, we occasionally rerun our system back in time in order to create an updated archive of historical analyses and forecasts (called the "**rerun archive**"). The methods used and their setttings are consistent throughout the entire rerun.

The latest rerun is **Version 3**. This was released in November 2022, and covers the time period 2013.09.01 - 2022.10.30. This archive can be combined with the operational archive to form a continuous time series from 2013.09.01 to the current time. For the time period where there is an overlap in operational and rerun archives, you should preferentially use the data from the latest rerun archive, since these will potentially have been produced using newer and better methods.

The older rerun versions (1 and 2) should no longer be used. They are kept for reference purposes. We aim to release new reruns in the future when the methodology of the operational forecasts change significantly. Note that the current operational forecasts are not guaranteed to use the same methods as the latest rerun archive. We generally operationalize new improved methods as soon as they are ready, such that users of the operational forecasts (e.g. Yr) always receive the best forecasts we can make.

The various data streams are described as follows:

* **MET Nordic operational real-time stream**:
    * Availability: last 4 days
    * Analyses and forecasts runs every hour
* **MET Nordic operational archive stream**:
    * Availability: 2018.03.01 - now
    * Analyses available for every hour, forecasts available at 00Z, 06Z, 12Z, and 18Z.
* **MET Nordic archive version 3 stream**:
    * Released November 2022.
    * Availability: 2013.09.01 - 2022.10.31
    * Analyses available for every hour, forecasts available at 00Z, 06Z, 12Z, and 18Z.
    * Changes relative to Version 22:
       * Fixed a bug in short-wave radiation
       * Added long-wave radiation to analyses and forecasts
       * Changed algorithm for estimating precipitation
       * Improved cloud cover analyses and forecasts using webcameras
       * Changes to operational system that reduces the number of holes in archive
* **MET Nordic archive version 2 stream**:
    * Released August 2020.
    * Changes relative to Version 1:
       * Improved Data quality control for precipitation. A larger number of observations have been used.
       * Fixed minor issues for the other variables.
       * Dataset delivers wind speed and direction, instead of x and y wind, which version 1 provides.
       * Extend the time period covered by the dataset up to December 2019.
* **MET Nordic archive version 1 stream**:
    * released June 2019

The reruns use whatever NWP modelling system was available at the time. The advantage of this rerun archive is that it offers a consistent set of filenames using a consistent domain, despite the fact that there a several different generations of the underlying model throughout the period. The history of the underlying NWP models used is:

| Time period | Modelling system  |
|-----------|-----------------|
| 2020.02.04 - now | [MEPS (ensemble, 30 members)](https://thredds.met.no/thredds/catalog/meps25epsarchive/catalog.html) |
| 2016.11.08 - 2020.02.03 | [MEPS (ensemble, 10 members)](https://thredds.met.no/thredds/catalog/meps25epsarchive/catalog.html) |
| 2014.01.01 - 2016.11.07 | [MET AROME MetCoOp (deterministic)](https://thredds.met.no/thredds/catalog/aromemetcoopstarc/catalog.html) |
| 2013.09.17 - 2013.12.31 | [MET AROME Norway (deterministic)](https://thredds.met.no/thredds/catalog/aromenorwayarchive/catalog.html) |

## Files

The files are available through [https://thredds.met.no/thredds/metno.html](https://thredds.met.no/thredds/metno.html). See the [Data access](Data-access) page for information on how to download data. The **Latest** folder contains the most recently produced (last 4 days) analyses and forecasts. Data in this folder is produced redundantly in two separate datahalls to ensure high availability. The **Archive/Operational** folder  contains the analyses and forecasts that were produced operationally at the time. The **Archive/Rerun version 3** folder contains the most recent rerun of analyses and forecasts. Note that the archive folders are only available in one of our datahalls. When that particular datahall is down for maintenance then the archive will temporarily not be available.

This diagram shows in what folders you can expect to find files for certain time periods:

![Data layout](images/data_layout.png)

| Product | HTTP link/ OpenDap link |
|---------|-----------|
| Real-time analyses | https://thredds.met.no/thredds/fileServer/metpplatest/met_analysis_1_0km_nordic_{timestamp}.nc </br> https://thredds.met.no/thredds/dodsC/metpplatest/met_analysis_1_0km_nordic_{timestamp}.nc|
| Real-time forecasts | https://thredds.met.no/thredds/fileServer/metpplatest/met_forecast_1_0km_nordic_{timestamp}.nc </br> https://thredds.met.no/thredds/dodsC/metpplatest/met_forecast_1_0km_nordic_{timestamp}.nc|
| Archived operational analyses | https://thredds.met.no/thredds/fileServer/metpplatest/met_analysis_1_0km_nordic_{timestamp}.nc </br> https://thredds.met.no/thredds/dodsC/metpplatest/met_analysis_1_0km_nordic_{timestamp}.nc|
| Archived operational forecasts | https://thredds.met.no/thredds/fileServer/metpparchive/{year}/{month}/{day}/met_forecast_1_0km_nordic_{timestamp}.nc </br> https://thredds.met.no/thredds/dodsC/metpparchive/{year}/{month}/{day}/met_forecast_1_0km_nordic_{timestamp}.nc|
| Rerun 3 analyses | https://thredds.met.no/thredds/fileServer/metpplatest/met_analysis_1_0km_nordic_{timestamp}.nc </br> https://thredds.met.no/thredds/dodsC/metpplatestv3/met_analysis_1_0km_nordic_{timestamp}.nc|
| Rerun 3 forecasts | https://thredds.met.no/thredds/fileServer/metpparchive/{year}/{month}/{day}/met_forecast_1_0km_nordic_{timestamp}.nc </br> https://thredds.met.no/thredds/dodsC/metpparchivev3/{year}/{month}/{day}/met_forecast_1_0km_nordic_{timestamp}.nc|




The products have the following filenames:
- Analyses: `met_analysis_1_0km_nordic_{timestamp}.nc`
- `met_forecast_1_0km_nordic_{timestamp}.nc`

where timestamp = {year}{month}{day}T{hour}Z (UTC or Zulu Time Zone), e.g. 20200601T12Z.

Filenames are organized as follows:

* [MET post-processed products](https://thredds.met.no/thredds/metno.html)
   * [Latest](https://thredds.met.no/thredds/catalog/metpplatest/catalog.html) Real-time updates and most recent data (latest 4 days).
   * [Archive](https://thredds.met.no/thredds/metno.html) 
     * [Operational](https://thredds.met.no/thredds/catalog/metpparchive/catalog.html) Archive of teal-time products.
        * ```{year}/{month}/{day}/met_analysis_1_0km_nordic_{timestamp}.nc```
        * ```{year}/{month}/{day}/met_forecast_1_0km_nordic_{timestamp}.nc```
     * [Rerun_version_3](https://thredds.met.no/thredds/catalog/metpparchivev3/catalog.html) Most recent re-run of past periods. The methods used might not coincide with the current operational methods (i.e. files in _Latest_ and _Archive_ directories might differ from the files in this directory). Analyses for every hour are stored, however only the 00Z, 06Z, 12Z, and 18Z run of the forecast are stored.
        * ```{year}/{month}/{day}/met_analysis_1_0km_nordic_{timestamp}.nc```
        * ```{year}/{month}/{day}/met_forecast_1_0km_nordic_{timestamp}.nc```
     * [Rerun_version_2](https://thredds.met.no/thredds/catalog/metpparchivev2/catalog.html) Old re-run of past periods.
     * [Rerun_version_1](https://thredds.met.no/thredds/catalog/metpparchivev1/catalog.html) Old re-run of past periods.

Files ending in `_latest.nc` always point to the most recently produced files.

Parameters
------------

Here are the variables that are available in the dataset. The starting point is the raw model output at 2.5 km resolution, which is then downscaled to 1km and then in some cases bias-corrected using observations.

|NetCDF name                       | Description
|--------------------------------- | ------------------------------------------------------------------------ |
| air_pressure_at_sea_level | Instantaneous air pressure reduced to sea level. Nearest neighbour. |
| air_temperature_2m               | Instantaneous temperature at 2 m. Downscaling from 2.5 km to 1 km using elevation gradient approach. Bias-correction using optimal interpolation observations from Netatmo, WMO-stations from MET and FMI, and other non-WMO stations in Norway. Forecast correction using a weighted average of recent temperature biases. |
| cloud_area_fraction | Fraction of sky covered by cloud. Bias corrected using webcameras from Luftambulansen. Correction to forecast 3 hours into the future. Nearest neighbour. 
| integral_of_surface_downwelling_shortwave_flux_in_air_wrt_time | The time integral of incoming solar radiation at the surface over the hour leading up to the timestamp. The units are therefore W/m^2 s. Nearest neighbour. |
| integral_of_surface_downwelling_longwave_flux_in_air_wrt_time | The time integral of long wave radiation at the surface over the hour leading up to the timestamp. The units are therefore W/m^2 s. Nearest neighbour. Not yet available in reruns |
| precipitation_amount | Precipitation accumulated over the hour leading up to the timestamp. Nearest neighbour downscaling. Bias-correction using observations from Netatmo, WMO-stations from MET and FMI, non-WMO stations in Norway, and radar. No forecast correction.|
| relative_humidity_2m | Instantaneous relative humidity at 2 m. Nearest neighbour. |
| wind_speed_10m | 10 minute average speed of wind at 10m. Downscaling using an elevation gradient method |
| wind_direction_10m | 10 minute average direction of wind at 10m. Direction is where wind is from, and 0 indicates wind from North. Downscaling using an elevation gradient method |

(*) ["integral_of_Y_wrt_X"](https://cfconventions.org/Data/cf-standard-names/28/build/cf-standard-name-table.html) means int Y dX. The data variable should have an axis for X specifying the limits of the integral as bounds. "wrt" means with respect to. The surface called "surface" means the lower boundary of the atmosphere. "shortwave" means shortwave radiation. Downwelling radiation is radiation from above. It does not mean "net downward". Surface downwelling shortwave is the sum of direct and diffuse solar radiation incident on the surface, and is sometimes called "global radiation". When thought of as being incident on a surface, a radiative flux is sometimes called "irradiance". In addition, it is identical with the quantity measured by a cosine-collector light-meter and sometimes called "vector irradiance". In accordance with common usage in geophysical disciplines, "flux" implies per unit area, called "flux density" in physics.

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
You may find more information in the [open issues](https://github.com/metno/NWPdocs/issues) or [closed issues](https://github.com/metno/NWPdocs/issues?q=is%3Aissue+is%3Aclosed). If you want to contact us for something related to the dataset, we encourage you to open an [issue](https://github.com/metno/NWPdocs/issues). If you want to send us a mail, please put all on cc:

- Ivar Seierstad (ivaras[at]met.no)
- Thomas Nipen (thomasn[at]met.no)
- Cristian Lussana (cristianl[at]met.no)