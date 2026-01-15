**Updated: January, 2026**: MET Nordic Reanalysis Versions 1 and 2 are no longer accessible. Version 3 will remain available until 
1st May 2026. Users are encouraged to transition to MET Nordic Reanalysis Version 4.

**Important Note** Our archiving system may occasionally undergo planned maintenance or experience temporary outages. If you are unable to find the files as described below, please check the [system status](https://status.met.no/).

[Overview](#overview)<br>
[Available data streams](#available-data-streams)<br>
[Files](#files)<br>
[Parameters](#parameters)<br>
[Known data issues](#known-data-issues)<br>
[Experimental probabilistic parameters](#experimental-probabilistic-parameters)<br>
[Experimental long-term consistent product](#experimental-long-term-consistent-product)<br>
[Derived products](#derived-products)<br>
[References](#references)<br>
[More information](#more-information)<br>

## Overview

The MET Nordic dataset consists of post-processed products that (a) describe the current and past weather (analyses), and (b) give our best estimate of the weather in the future (forecasts). The products integrate output from MetCoOp Ensemble Prediction System (MEPS) as well as measurements from various observational sources, including crowdsourced weather stations. These products are **deterministic**, that is they contain only a single realization of the weather.

**MET Nordic Analysis** is the analysis product, which contains the weather for a given hour. **MET Nordic Forecast** is the most up-to-date forecast forward in time. The forecast length can vary from 58 to 64 hours, depending on how recent the available model input is. Both products are updated every hour as new observations and model fields become available. The dataset covers Norway, Denmark, Sweden, Finland, and part of the Baltic countries (see map on [overview page](https://github.com/metno/NWPdocs/wiki)). The grid has a spacing of 1 km. The coordinate reference system used is Lambert conformal conic and the proj4 string is
"+proj=lcc +lat_0=63 +lon_0=15 +lat_1=63 +lat_2=63 +no_defs +R=6.371e+06".

The forecast product forms the basis for the forecasts on Yr (https://www.yr.no). Both analyses and forecasts are freely available for download.

## Available data streams

The MET Nordic products are available in real-time and in our archive. The **real-time stream** contains the most recently produced (last 3 days) analyses and forecasts. Data in this folder is produced redundantly in two separate datahalls to ensure high availability. 

Operationally produced data are archived, called the **operational archive**. 
Additionally, we occasionally rerun our system back in time in order to create an updated archive of historical analyses and forecasts, called the **rerun archive**. The methods used and their settings are consistent throughout such a rerun.

The latest rerun is **Version 4**. This was firstly released in August 2025 and officially in January 2026, and covers the time period 2012.09.01T03Z - 2025.10.31T23Z. This archive can be combined with the operational archive to form a continuous time series from 2012.09.01 to the current time. For the time period where there is an overlap in operational and rerun archives, you should preferentially use the data from the latest rerun archive, since these will potentially have been produced using newer and better methods.
We aim to release new reruns in the future when the methodology of the operational forecasts change significantly. Note that the current operational forecasts are not guaranteed to use the same methods as the latest rerun archive. As of the present date (12th January 2026) the present operational archive is closer aligned with methods used in v4. We generally operationalize new improved methods soon after they are ready, such that users of the operational forecasts (e.g. Yr) always receive the best forecasts we can make.

The various data streams are summarized as follows:

* **MET Nordic operational real-time**:
    * Availability: last 3 days
    * Analyses and forecasts runs every hour
* **MET Nordic operational archive**:
    * Availability: 2018.03.01 - now
    * Analyses available for every hour, forecasts available at 00Z, 06Z, 12Z, and 18Z.
* **MET Nordic rerun archive version 4**:
    * Experimental release 1st August 2025
    * Official release 1st February 2026
    * Availability: 2012.09.01T03Z - 2025.10.31T23Z
    * Includes analyses only
    * Changes relative to Version 3:
       * Filled gaps for the long-wave radiation
       * Changed algorithm for estimating precipitation (Lussana et al. 2025)
       * More precipitation observations were included
       * Added correction for wind-induced undercatch for all precipitation observations (Lussana 2024)
       * Added correction for underestimation of precipitation for crowdsourced data (Lussana et al. 2023)
       * The experimental variables precipitation_amount_quantile and precipitation_amount_gt were removed
       * Variable others than precipitation_amount are copied from v3 and from the operational archive
       * Better metadata (global attributes follow ACDD convention and CF convention)

The data availability can be visualized like this. Users wanting the best continuous timeseries should use the boxes filled with ${\color{orange}solid}$ colours $${\color{red}\text{CHECK the new figure: should we change the name of the streams e.g. Latest -> Real-time}}$$:

$${\color{orange}\text{image to update}}$$
![Data layout](images/data_layout.png)

## Files

The files are available through [https://thredds.met.no/thredds/metno.html](https://thredds.met.no/thredds/metno.html) under the folder called **MET post-processed products**. See the [Data access](Data-access) page for information on how to download data $${\color{red}\text{The data access page should be updated}}$$.

The **Latest** folder contains the real-time stream of operational analyses and forecasts. The **Archive/Operational** folder contains the operational archive. The **Archive/Rerun version 4** folder contains the most recent rerun of analyses and forecasts. Note that archive folders are only available in one of our datahalls. When that particular datahall is down for maintenance then the archive will temporarily not be available (check the [system status](https://status.met.no/)).

Links to the products are described in the table below. To download a file over HTTPS, prepend the filename with `https://thredds.met.no/thredds/fileServer/`. To access data with OpenDAP, prepend the path with `https://thredds.met.no/thredds/dodsC/`.

| Stream | Filenames |
|---------|-----------|
| Operational real-time | `metpplatest/met_analysis_1_0km_nordic_{timestamp}.nc`<br>`metpplatest/met_forecast_1_0km_nordic_{timestamp}.nc` <br> `metpplatest/met_analysis_1_0km_nordic_latest.nc` <br> `metpplatest/met_forecast_1_0km_nordic_latest.nc` |
| Operational archive | `metpparchive/{year}/{month}/{day}/met_analysis_1_0km_nordic_{timestamp}.nc` <br> `metpparchive/{year}/{month}/{day}/met_forecast_1_0km_nordic_{timestamp}.nc` |
| Rerun archive version 4  | `metpparchivev4/{year}/{month}/{day}/met_analysis_1_0km_nordic_{timestamp}.nc` <br> `metpparchivev4/{year}/{month}/{day}/met_forecast_1_0km_nordic_{timestamp}.nc` |


where timestamp = {year}{month}{day}T{hour}Z (UTC or Zulu Time Zone), e.g. 20200601T12Z; Year is a 4-digit number (e.g. 2022); month  is a 2-digit number (e.g. 02 for February); and day is a 2-digit number. Files ending in `_latest.nc` always point to the most recently produced files.

An example of a HTTPS URL is: https://thredds.met.no/thredds/fileServer/metpparchive/2020/06/01/met_analysis_1_0km_nordic_20200601T12Z.nc. An example OpenDAP URL is: https://thredds.met.no/thredds/dodsC/metpparchive/2020/06/01/met_analysis_1_0km_nordic_20200601T12Z.nc.

$NOTE$ Our archiving system may occasionally undergo planned maintenance or experience temporary outages. If you are unable to find the files as described above, please check the [system status](https://status.met.no/).

Parameters
------------

Here are the variables that are available in the dataset. The starting point is the raw model output at 2.5 km resolution, which is then downscaled to 1km and then in some cases bias-corrected using observations.

|NetCDF name |Description|Units|
|------------|-----------|-----|
| air_pressure_at_sea_level | Instantaneous air pressure reduced to sea level.  Bilinear interpolation from 2.5 km NWP. | pa|
| air_temperature_2m | Instantaneous temperature at 2 m. Downscaling from 2.5 km to 1 km using elevation gradient approach. Bias-correction using optimal interpolation observations from Netatmo, WMO-stations from MET and FMI, and other non-WMO stations in Norway. Forecast correction using a weighted average of recent temperature biases. | K|
| cloud_area_fraction | Fraction of sky covered by cloud. Bias corrected using webcameras from Luftambulansen. Correction to forecast 3 hours into the future. Bilinear interpolation from 2.5 km NWP. | 1|
| integral_of_surface_downwelling_<br>shortwave_flux_in_air_wrt_time | The time integral of incoming solar radiation at the surface over the hour leading up to the timestamp. The units are therefore W/m^2 s. Nearest neighbour interpolation from 2.5 km NWP. |W s m⁻²|
| integral_of_surface_downwelling_<br>longwave_flux_in_air_wrt_time** | The time integral of long wave radiation at the surface over the hour leading up to the timestamp. The units are therefore W/m^2 s. Nearest neighbour interpolation from 2.5 km NWP. |W s m⁻²|
| precipitation_amount | Precipitation accumulated over the hour leading up to the timestamp. Nearest neighbour downscaling. Bias-correction using observations from Netatmo, WMO-stations from MET and FMI, non-WMO stations in Norway, and radar. No forecast correction.|mm|
| relative_humidity_2m | Instantaneous relative humidity at 2 m.  Bilinear interpolation from 2.5 km NWP. |1|
| wind_speed_10m | 10 minute average speed of wind at 10m. Downscaling using an elevation gradient method. |m/s|
| wind_direction_10m | 10 minute average direction of wind at 10m. Direction is where wind is from, and 0 indicates wind from North (90 is from East). Downscaling using an elevation gradient method. Nearest neighbour interpolation from 2.5 km NWP. |degree|
| altitude | Altitude above sea-level of each grid cell |m|
| land_area_fraction | Fraction of each grid cell that is land (not sea) |1|

(*) ["integral_of_Y_wrt_X"](https://cfconventions.org/Data/cf-standard-names/28/build/cf-standard-name-table.html) means int Y dX. The data variable should have an axis for X specifying the limits of the integral as bounds. "wrt" means with respect to. The surface called "surface" means the lower boundary of the atmosphere. "shortwave" means shortwave radiation. Downwelling radiation is radiation from above. It does not mean "net downward". Surface downwelling shortwave is the sum of direct and diffuse solar radiation incident on the surface, and is sometimes called "global radiation". When thought of as being incident on a surface, a radiative flux is sometimes called "irradiance". In addition, it is identical with the quantity measured by a cosine-collector light-meter and sometimes called "vector irradiance". In accordance with common usage in geophysical disciplines, "flux" implies per unit area, called "flux density" in physics.

(**) This variable is missing for 2012.09.01T03Z - 2014.09.30T08Z
 (see [Known data issues](#known-data-issues)) ($${\color{red} \text{CHECK: Should we fill in the gap with long-wave radiation from MET Nordic LTC/NORA3?}}$$)

The reruns use whatever NWP modelling system was available at the time. The advantage of this rerun archive is that it offers a consistent set of filenames using a consistent domain, despite the fact that there a several different generations of the underlying model throughout the period. The history of the underlying NWP models used is:

| Time period | Modelling system  |
|-----------|-----------------|
| 2020.02.04 - now | [MEPS (ensemble, 30 members)](https://thredds.met.no/thredds/catalog/meps25epsarchive/catalog.html) $$\color{red} CHECK$$ We use only 10 members (both in v4 and in the real time) for the analysis and 15 for the forecast. Should we modify this row? In addition, the 29th of October 2024 we went from 10 to 15 members for the forecast (see gitlab), should we keep track of that? |
| 2016.11.08 - 2020.02.03 | [MEPS (ensemble, 10 members)](https://thredds.met.no/thredds/catalog/meps25epsarchive/catalog.html) |
| 2014.01.01 - 2016.11.07 | [MET AROME MetCoOp (deterministic)](https://thredds.met.no/thredds/catalog/aromemetcoopstarc/catalog.html) |
| 2013.12.21 - 2013.12.31 | [MET AROME Norway (deterministic)](https://thredds.met.no/thredds/catalog/aromenorwayarchive/catalog.html) |
| 2012.09.01 - 2013.12.21 | MET AROME MetCoOp reforecast (deterministic) |

## Known data issues $${\color{red} \text{CHECK}}$$
Here are a list of issues with the dataset that we are aware of:
1) The background NWP model used changes significantly on 2016-11-08. Prior to this, NWP modelling system contains a single deterministic model run. After this date, the system consists of an ensemble of model runs. We have used different methods when assimilating observations into the MET Nordic dataset. Our view is that the dataset has higher quality after 2016-11-08.

2) The background NWP model used for the analysis was not available for the time period 2019-03-03T13 to 2019-03-04T02. We have used forecast from the ECMWF model downscaled to 1.0 km to fill in this gap. We use longwave and shortwave radations from MET Nordic LTC/NORA3 for this period.

3) Longwave radiation is not available in the reanalysis for the time period 2012.09.01T03Z - 2014.09.30T08Z (AROME does not have longwave radiation for this period).

4) In 2012 and early 2013, FMI uses as convention -1 for 0 mm precipitation. Our algorithms ignores these values. 


## Experimental long-term consistent product $$\color{green} CHECKED$$

We have plans to post-process climate reanalysis datasets with similar methods as those used for MET Nordic analysis, such that additional data streams will be added to those presented above in Section [Available data streams](#available-data-streams).
Datasets based on reanalyses will allow for: i) reconstruction of longer time periods; ii) provide long-term consistent gridded fields of near-surface variables.

Currently, we have post-processed the NORA3 dataset (Haakenstad et al. 2021; Haakenstad and Breivik 2022) with statistical methods and the NORA3 near-surface fields are now available on the MET Nordic grid (1 km of grid spacing). The parameters considered are those described in the Table [Parameters](#parameters).

It is worth remarking that i) currently we have not combined NORA3 variables with observational data, though this is in our plan for the future; ii) this data stream is made available to the general public as an experimental product, which means that we have carried out a limited quality check of the data and that the dataset may change without warnings.

The data stream is summarized as follows:

* **MET Nordic long-term consistent**:
    * Released June 2023. Last Update January 2026.
    * Availability: 1958.08.02 - 2025.12.31 (updated with the latest data 3-4 times a year)
    * Includes analyses only
    * based on NORA3 hourly fields of near-surface variables

The dataset can be accessed as described in Section [Files](#files), at the path:

| Stream | Filenames |
|---------|-----------|
| Long-term consistent version 1 | `metppltcarchivev1/{year}/{month}/{day}/met_analysis_ltc_1_0km_nordic_{timestamp}.nc` |

An example of a HTTPS URL is: https://thredds.met.no/thredds/fileServer/metppltcarchivev1/2020/06/01/met_analysis_ltc_1_0km_nordic_20200601T12Z.nc. An example OpenDAP URL is: https://thredds.met.no/thredds/dodsC/metppltcarchivev1/2020/06/01/met_analysis_ltc_1_0km_nordic_20200601T12Z.nc.

## Derived products $$\color{green} CHECKED$$

**Updated: 15th January, 2026**: Currently, we are producing the aggregated variables for version 4.

We make available some products derived from the original MET Nordic analysis hourly gridded fields on the native grid of the original product.
The derived products can be divided in two main classes: i) 3-hour or daily time-aggregated products; ii) climate indices.

These products are provided with limited support. The derived products for the data stream "Operational real-time" are updated on a daily/3-hourly basis. The other products will be updated periodically at our best convenience. You are welcome to use the products and report issues, but we reserve the right to respond and resolve reported problems with lower priority than for the other MET Nordic products.

Links to the products are similar to what described in Section [Files](#files).
The specific indications for these files are shown in the following table:

| Product | Data Stream | Filenames |
|---------|-------------|-----------|
| Time aggregation | Operational real-time | `force_derived_products/met_nordic_analysis/{year}/{month}/{day} met_analysis_1_0km_nordic_{variable}_{timeAgg}_{timestamp}.nc` |
| Time aggregation | Rerun archive version 4 | `force_derived_products/met_nordic_analysis/archive/rerun_version_4/daily_products/{year}/{month}/{day}/met_analysis_1_0km_nordic_{variable}_{timeAgg}_{timestamp}.nc` |
| Climate indices | Rerun archive version 4 | `force_derived_products/archive/rerun_version_4/climate_indices/{category}/{year}/ met_analysis_ltc_1_0km_nordic_{climateIndex}_{timeAggIndex}_{timestamp}.nc` |
| Time aggregation | Long-term consistent version 1 | `force_derived_products/met_nordic_analysis/long_term_consistent/version_1/daily_products/{year}/{month}/{day}/met_analysis_ltc_1_0km_nordic_{variable}_{timeAgg}_{timestamp}.nc` |
| Climate indices | Long-term consistent version 1 | `force_derived_products/long_term_consistent/version_1/climate_indices/{category}/{year}/ met_analysis_ltc_1_0km_nordic_{climateIndex}_{timeAggIndex}_{timestamp}.nc` |

where for time aggregation: variable = {tx (max temperature); tn (min temperature); tg (mean temperature); rr (precipitation total)}; timeAgg = { 24h (daily aggregation); 03h (3-hour aggregation)}; timestamp = end of the aggregation time period.

For climate indices: category = {precipitation; multi; heat; drought; cold} plus {average, reference}; climateIndex see [the indices dictionary](https://surfobs.climate.copernicus.eu/userguidance/indicesdictionary.php); timeAggIndex = {yr (yearly); hf (half-yearly); seas (season); mon (monthly)}; timestamp = end of the aggregation time period.

## References 

* [Ensemble-based statistical interpolation of atmospheric variables near the surface](https://rmets.onlinelibrary.wiley.com/doi/10.1002/qj.5046) C Lussana, TN Nipen, B Ménétrier, IA Seierstad, 2025
* [Adopting Citizen Observations in Operational Weather Prediction](https://journals.ametsoc.org/view/journals/bams/101/1/bams-d-18-0237.1.xml)
TN Nipen, IA Seierstad, C Lussana, J Kristiansen, Ø Hov, 2020:
_Bulletin of the American Meteorological Society_ **101** (1), E43-E57
*  [TITAN automatic spatial quality control of meteorological in-situ observations](https://asr.copernicus.org/articles/17/153/2020/)
L Båserud, C Lussana, TN Nipen, IA Seierstad, L Oram, T Aspelien
_Advances in Science and Research_ **17**, 153-163
* [Ensemble-based statistical interpolation with Gaussian anamorphosis for the spatial analysis of precipitation](https://npg.copernicus.org/articles/28/61/2021/)
C Lussana, TN Nipen, IA Seierstad, and CA Elo, 2021: _Nonlinear Processes in Geophysics_
* [Spatial interpolation of two‐metre temperature over Norway based on the combination of numerical weather prediction ensembles and in situ observations](https://doi.org/10.1002/qj.3646)
C Lussana, IA Seierstad, TN Nipen, and L Cantarello, 2019: _Q J R Meteorol Soc._
* [Exploratory analysis of citizen observations of hourly precipitation over Scandinavia](https://asr.copernicus.org/articles/20/35/2023/) C Lussana, E. Baietti, L. Båserud, T. N. Nipen, and I. A. Seierstad, 2023: _Advances in Science and Research_, 20, 35-48.
* [NORA3: A Nonhydrostatic High-Resolution Hindcast of the North Sea, the Norwegian Sea, and the Barents Sea](https://journals.ametsoc.org/view/journals/apme/60/10/JAMC-D-21-0029.1.xml) Haakenstad, H., Ø. Breivik, B. R. Furevik, M. Reistad, P. Bohlinger, and O. J. Aarnes, 2021: NORA3: A Nonhydrostatic High-Resolution Hindcast of the North Sea, the Norwegian Sea, and the Barents Sea. J. Appl. Meteor. Climatol., 60, 1443–1464, https://doi.org/10.1175/JAMC-D-21-0029.1. 
* [NORA3. Part II: Precipitation and Temperature Statistics in Complex Terrain Modeled with a Nonhydrostatic Model](https://journals.ametsoc.org/view/journals/apme/61/10/JAMC-D-22-0005.1.xml) Haakenstad, H., and Ø. Breivik, 2022: NORA3. Part II: Precipitation and Temperature Statistics in Complex Terrain Modeled with a Nonhydrostatic Model. J. Appl. Meteor. Climatol., 61, 1549–1572, https://doi.org/10.1175/JAMC-D-22-0005.1.
* [Enhancing hourly precipitation estimates: Addressing wind-induced loss in the combination of modelled and observed data](https://www.met.no/publikasjoner/met-report/met-report-2024/_/attachment/inline/aed15bb3-21bb-4b76-8f48-ee418d0a6a8e:60e97ef716cd25566c95cb167349da640fce79d8/MET-report-5.2024-R2%20(1).pdf) C Lussana. MET report 05-2024.

Previous MET Nordic datasets 
----------------------------

* **MET Nordic rerun archive version 3 (WARNING: This data stream is no longer accessible)**:
    * Released January 2023.
    * Availability: 2012.09.01 - 2023.01.31
    * Includes analyses only
    * Changes relative to Version 2:
       * Fixed a bug in short-wave radiation
       * Added long-wave radiation
       * Changed algorithm for estimating precipitation
       * Experimental variables precipitation_amount_quantile (10th and 90th percentiles of the precipitation distribution) and precipitation_amount_gt (Probability of exceeding 0.1 mm of precipitation) are available for the time period 2016.11.08-2023.01.31
       * Improved cloud cover analyses and forecasts using webcameras

* **MET Nordic rerun archive version 2 (WARNING: This data stream is no longer accessible)**:
    * Released August 2020.
    * Changes relative to Version 1:
       * Improved Data quality control for precipitation. A larger number of observations have been used.
       * Fixed minor issues for the other variables.
       * Dataset delivers wind speed and direction, instead of x and y wind, which version 1 provides.
       * Extend the time period covered by the dataset up to December 2019.
* **MET Nordic rerun archive version 1 (WARNING: This data stream is no longer accessible)**:
    * released June 2019

More information
----------------
You may find more information in the [open issues](https://github.com/metno/NWPdocs/issues) or [closed issues](https://github.com/metno/NWPdocs/issues?q=is%3Aissue+is%3Aclosed). If you want to contact us for something related to the dataset, we encourage you to open an [issue](https://github.com/metno/NWPdocs/issues). If you have any questions regarding the MET Nordic datasets please use this email address: metnordic[at]met.no