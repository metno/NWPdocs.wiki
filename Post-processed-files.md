The operational archive contains the analyses and forecasts that were produced operationally at the time. 
The “Rerun version 1” folder will contain analyses for a 6 year period (Autumn 2013 to Winter 2018).
To download a file, just click on it. See also [Downloading subset of a NetCDF-file from thredds](https://drive.google.com/file/d/1Mmt_l88x74wXbui1lgCVEI56egtLcW01/view).

The files are organized as follows:

* [MET post-processed products](https://thredds.met.no/thredds/metno.html)
   * [Latest](https://thredds.met.no/thredds/catalog/metpplatest/catalog.html) Real-time updates and most recent data (latest 4 days). Directory structure:
      * met_analysis_1_0km_nordic_latest.nc
      * met_analysis_1_0km_nordic_<_timestamp_>.nc
      * met_forecast_1_0km_nordic_latest.nc
      * met_forecast_1_0km_nordic_<_timestamp_>.nc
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

Model fields
------------

The model fields used in the post-processing are derived from different NWP model systems, depending on the time period.

| time period | background model | File type |
|:-----------:|:-----------------:|:---------:|
| 2016.11.08 - 2019.04.30 | MEPS (ensemble, 10 members) | [ meps_extracted_2_5km_<_date_>T<_hour_>Z.nc](https://thredds.met.no/thredds/catalog/meps25epsarchive/catalog.html) |
| 2014.06.18 - 2016.11.07 | MET AROME MetCoOp (deterministic) | [AROME_MetCoOp_<_hour_>_fp.nc_<_date_>](https://thredds.met.no/thredds/catalog/aromemetcoopstarc/catalog.html) |
| 2014.01.01 - 2014.06.17 | MET AROME MetCoOp (deterministic) | [arome_metcoop2_5km_<_date_>_<_hour_>.nc](https://thredds.met.no/thredds/catalog/aromemetcoopstarc/catalog.html) |
| 2013.09.17 - 2013.12.31 | MET AROME Norway (deterministic) | [AROME_Norway25_<_hour_>.nc_<_date_>](https://thredds.met.no/thredds/catalog/aromenorwayarchive/catalog.html) |


Spatial grid
------------

The grid has a spacing of 1km.

The coordinate reference system used Lambert conformal conic and the proj4 string is
* +proj=lcc +lat_0=63 +lon_0=15 +lat_1=63 +lat_2=63 +no_defs +R=6.371e+06

Data Format
-----------

The model fields are in NetCDF and they follows the [CF Conventions and Metadata](https://cfconventions.org/).