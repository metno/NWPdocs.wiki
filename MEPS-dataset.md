[About MEPS](https://github.com/metno/NWPdocs/wiki/MEPS-dataset#about-meps) <br>
[MEPS file overview](https://github.com/metno/NWPdocs/wiki/MEPS-dataset#meps-file-overview) <br>
[MEPS parameters](https://github.com/metno/NWPdocs/wiki/MEPS-dataset#meps-parameters) <br>
[Archive strategy](https://github.com/metno/NWPdocs/wiki/MEPS-dataset#archive-strategy) <br>
[Differences between MEPS and AROME-Arctic](https://github.com/metno/NWPdocs/wiki/MEPS-dataset#differences-between-meps-and-arome-arctic) <br>
[Domains](https://github.com/metno/NWPdocs/wiki/MEPS-dataset#domains)

<br>
## About MEPS
The MetCoOp Ensemble Prediction System (MEPS) covers Scandinavia and Finland (the green bounding box in the [map below](https://github.com/metno/NWPdocs/wiki/MEPS-dataset#domains)). MEPS provides 30 ensemble members every six hours with leadtimes out to 61 hours and a spatial grid spacing of 2.5 km. The control member is output with forecast leadtime of 66 hours. We store a wealth og information from the model, including ground field, surface fields, and fields throughout the atmosphere.

<br>
## MEPS file overview 
Files are structured in a [MEPS latest](https://thredds.met.no/thredds/catalog/mepslatest/catalog.html) catalogue with most recent files, and the [MEPS archive](https://thredds.met.no/thredds/catalog/meps25epsarchive/catalog.html). 

File name convention: <br>
\<model>\_\<form>\_\<resolution>\_\<DTG of forecast>.\<type> <br>
\<form> is "det" for Control member output, or "lagged_Xh_subset\/latest" for X hour lagged ensemble output.

### Contents of MEPS latest catalogue ###
Unless otherwise specified, the file is only available as ncml.

* xxxx_latest.nc
  * Link to the latest available output, where applicable. Not compatible with ncml.
* meps_det_2_5km_YYYYMMDDThhZ.ncml
  * Output from Control member. Contains most forecast parameters on surface, model level and pressure levels
* meps_lagged_6_h_subset_2_5km_YYYYMMDDThhZ.ncml
  * Output from ensemble. Contains several surface parameters, and some pressure level parameters. Updated every 3 hours.
* meps_lagged_6_h_latest_2_5km_YYYYMMDDThhZ.nc
  * Output from ensemble. Contains a bare minimum of surface parameters. Updated every hour.
  * Available as ncml or nc. 
* meps_det_vc_2_5km_YYYYMMDDThhZ.nc
  * Output from Control member. Contains vertical profiles and cross sections. NOT output on structured grid.
  * Available as ncml or nc.
* meps_lagged_6_h_vc_2_5km_YYYYMMDDThhZ.ncml
  * Output from ensemble. Contains vertical profiles and cross sections.
* meps_det_thunder_2_5km_YYYYMMDDThhZ.nc
  * Contains output for lightning related products (thunderstorm_index_combined and helicopter_triggered_index)
* meps_det_ppalgs_2_5km_YYYYMMDDThhZ.ncml
  * To be phased out.
* archive
  * Link to the latest files added to MEPS archive, including static url for the latest files.

### Contents of MEPS archive catalogue ###
All files available as NetCDF
* meps_det_2_5km_YYYYMMDDThhZ.nc
  * Updated every 3 hours
* meps_lagged_6_h_subset_2_5km_YYYYMMDDThhZ.nc
  * Updated every 6 hours
* meps_det_thunder_2_5km_YYYYMMDDThhZ.nc
* meps_det_ppalgs_2_5km_YYYYMMDDThhZ.nc


<br>
## MEPS parameters
There is a wide range of parameters available in the output files. Below is an explanation for some of the parameters. For the others we refer to the metadata in the files themselves.

### Precipitation type
is an index integer value from 1 to 8:
1. Drizzle
2. Rain
3. Sleet
4. Snow
5. Freezing drizzle
6. Freezing rain
7. Graupel
8. Hail

### Forecast reference time
[CF convention definition](https://cfconventions.org/Data/cf-standard-names/current/build/cf-standard-name-table.html)

The forecast reference time in NWP is the "data time", the time of the analysis from which the forecast was made. It is not the time for which the forecast is valid; the standard name of time should be used for that time.

Sometimes also referred to as the model run time, the analysis time or generating time. A valid forecast for a given time can originate from different model runs the reference time together with the forecast time can uniquely identify a forecast step.

air_temperature_2m: temperature 2 meters above ground <br> 
air_temperature_pl: pressure levels. <br>
The levels are defined in the variable ``pressure``


<br>
## Archive strategy 
MEPS output are produced in the [MEPS latest](https://thredds.met.no/thredds/catalog/mepslatest/catalog.html) catalogue, and some files are copied to [MEPS archive](https://thredds.met.no/thredds/catalog/meps25epsarchive/catalog.html) as described above. Files are kept under MEPS latest for a few days.

Most of the files under archive are kept indefinitely, however after 16 months the following files are removed (see [notification ticket](https://status.met.no/incidents/2z3n79hq5lgh): <br>
meps\_det\_\*.nc on 03,09,15,21Z, i.e. control runs on intermediate cycles <br>
meps\_lagged\_6\_h\_vc\_\*.nc on 06,12,18Z - vertical profiles/sections for all except 00Z cycle <br>
meps\_det\_ppalgs\_\*.nc - all except 00Z <br>  


<br>
## Differences between MEPS and AROME-Arctic
In general, AA is following MEPS updates after some delay <br>
The following list is explicit changes in AROME-Arctic which are NOT in MEPS:

* (Domain and EPS settings)
* Radar assimilation set to NO
* STATNW = no (statistical cloud scheme) We have seen in 500m experiments that it provides a higher negative bias in low cloud cover in Svalbard.
* SICE scheme 
* xrimax = 0 in AA set to 0.4 in MEPS, Maximum allowed Richardson number in the surface layer
* MODESEHS_OBS=0 in AA set to 1 in MEPS, Mode-S EHS
* No MWHS2 in AA, FengYun-3C


<br>
## Domains
Here are shown the domains for the different model outputs: 

![DomainMap](images/domainsshort.png)

Framed by the Blue contour is Arome Arctic, Green is MEPS, and Red  is the YR-product domain (Accessible as Postproduced).
