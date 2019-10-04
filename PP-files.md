The data are archived on MET Norway's lustre file system. 

The data are available for public download through MET Norway's THREDDS (Thematic Real-time Environmental Distributed Data Services).

To download a file, just click on it. See also [Downloading subset of a NetCDF-file from thredds](https://drive.google.com/file/d/1Mmt_l88x74wXbui1lgCVEI56egtLcW01/view).

The file system where MET Nordic analyses are stored is organized as follows:

* [MET post-processed products](http://thredds.met.no/thredds/metno.html)
   * [Latest](http://thredds.met.no/thredds/catalog/metpplatest/catalog.html) Real-time updates and most recent data (latest 4 days). Directory structure:
      * met_analysis_1_0km_nordic_latest.nc
      * met_analysis_1_0km_nordic_<_timestamp_>.nc
   * [Archive](http://thredds.met.no/thredds/metno.html) 
     * [Operational](http://thredds.met.no/thredds/catalog/metpparchive/catalog.html) Real-time products are moved into this directory after 4 days
        * <_year_>/ <_month_> / <_day_> / met_analysis_1_0km_nordic_<_timestamp_>.nc
     * [Rerun_version_1](http://thredds.met.no/thredds/catalog/metpparchivev1/catalog.html) Periodical re-run of past periods. The methods used might not coincide with the current operational methods (i.e. files in _Latest_ and _Archive_ directories might differ from the files in this directory)
        * <_year_>/ <_month_> / <_day_> / met_analysis_1_0km_nordic_<_timestamp_>.nc

timestamp = <_year_><_month_><_day_>T<_hour_>Z (UTC or Zulu Time Zone)

Spatial grid
------------

The grid has a spacing of 1km.

The coordinate reference system used Lambert conformal conic and the proj4 string is
* +proj=lcc +lat_0=63 +lon_0=15 +lat_1=63 +lat_2=63 +no_defs +R=6.371e+06

Data Format
-----------

The model fields are in NetCDF and they follows the [CF Conventions and Metadata](http://cfconventions.org/).