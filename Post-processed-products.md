Overview
--------

The Nordic post-processed products consists of products that describe the current weather and in the past (analyses) and our best estimate of the weather in the future (forecasts). The products integrate output from MetCoOp Ensemble Prediction System (MEPS) as well as measurements from professional stations, citizen stations, and radar. These products are **deterministic**, that is they contain only a single realization of the weather.

**MET Nordic Analysis** is the analysis product, which contains the weather for a given hour.

**MET Nordic Forecast** is the most up-to-date forecast forward in time. Note that the forecast length can vary from 58 to 64 hours, depending on how recent the available model input is. Both datasets are updated every hour as new observations and model fields become available. The datasets cover Norway, Denmark, Sweden, Finland, and part of the Baltic countries.

The forecast fields are used operationally on yr.no.

Spatial grid
------------

The grid has a spacing of 1km. The coordinate reference system used is Lambert conformal conic and the proj4 string is
```+proj=lcc +lat_0=63 +lon_0=15 +lat_1=63 +lat_2=63 +no_defs +R=6.371e+06```.

Reruns
------------

We have occasionally rerun the post-processing back in time to create an archive of historical analyses. The choice and settings of the methods we use is consistent for the entire rerun. The reruns use whatever NWP modelling system was available at the time. The advantage of this rerun archive is that it offers a consistent set of filenames using a consistent domain, despite the fact that there a several different generations of the underlying model throughout the period.

We have made two reruns. **Rerun version 1** contains data from Autumn 2013 to Winter 2018. **Rerun version 2** contains data for Autumn 2013 to Spring 2020. In addition, we archive all operational analyses. This means that the operational archive combined with Rerun version 2 gives a complete archive from Autumn 2013 up until the current time.

| Time period | Modelling system  |
|-----------|-----------------|
| 2020.02.04 - now | [MEPS (ensemble, 30 members)](https://thredds.met.no/thredds/catalog/meps25epsarchive/catalog.html) |
| 2016.11.08 - 2020.02.03 | [MEPS (ensemble, 10 members)](https://thredds.met.no/thredds/catalog/meps25epsarchive/catalog.html) |
| 2014.01.01 - 2016.11.07 | [MET AROME MetCoOp (deterministic)](https://thredds.met.no/thredds/catalog/aromemetcoopstarc/catalog.html) |
| 2013.09.17 - 2013.12.31 | [MET AROME Norway (deterministic)](https://thredds.met.no/thredds/catalog/aromenorwayarchive/catalog.html) |

Files
------------

The files are organized as follows. The **Latest** folder contains the most recently produced (last 4 days) analyses and forecasts. The **Archive/Operational** folder  contains the analyses and forecasts that were produced operationally at the time. The **Archive/Rerun version 1** folder contains analyses for Autumn 2013 to Winter 2018. The **Archive/Rerun version 2** folder a recently rerun of analyses for Autumn 2013 to Spring 2020.

Filenames are organized as follows:

* [MET post-processed products](https://thredds.met.no/thredds/metno.html)
   * [Latest](https://thredds.met.no/thredds/catalog/metpplatest/catalog.html) Real-time updates and most recent data (latest 4 days). Directory structure:
      * ```met_analysis_1_0km_nordic_latest.nc```
      * ```met_analysis_1_0km_nordic_<_timestamp_>.nc```
      * ```met_forecast_1_0km_nordic_latest.nc```
      * ```met_forecast_1_0km_nordic_<_timestamp_>.nc```
   * [Archive](https://thredds.met.no/thredds/metno.html) 
     * [Operational](https://thredds.met.no/thredds/catalog/metpparchive/catalog.html) Real-time products are moved into this directory after 4 days
        * <_year_>/ <_month_> / <_day_> / met_analysis_1_0km_nordic_<_timestamp_>.nc
        * <_year_>/ <_month_> / <_day_> / met_forecast_1_0km_nordic_<_timestamp_>.nc
     * [Rerun_version_2](https://thredds.met.no/thredds/catalog/metpparchivev2/catalog.html) Most recent re-run of past periods. The methods used might not coincide with the current operational methods (i.e. files in _Latest_ and _Archive_ directories might differ from the files in this directory).
        * <_year_>/ <_month_> / <_day_> / met_analysis_1_0km_nordic_<_timestamp_>.nc
     * [Rerun_version_1](https://thredds.met.no/thredds/catalog/metpparchivev1/catalog.html) Old re-run of past periods. The methods used might not coincide with the current operational methods (i.e. files in _Latest_ and _Archive_ directories might differ from the files in this directory). Analyses for every hour are stored, however only the 06Z run of the forecast is stored.
        * <_year_>/ <_month_> / <_day_> / met_analysis_1_0km_nordic_<_timestamp_>.nc
        * <_year_>/ <_month_> / <_day_> / met_forecast_1_0km_nordic_<_timestamp_>.nc

timestamp = <_year_><_month_><_day_>T<_hour_>Z (UTC or Zulu Time Zone)


More information
----------------

Ivar Seierstad (ivaras@met.no)
Thomas Nipen (thomasn@met.no)
Cristian Lussana (cristianl@met.no)