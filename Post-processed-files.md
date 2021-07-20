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