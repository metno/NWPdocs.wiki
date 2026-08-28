## !!! This page is under construction !!!

[Overview](#overview)<br>
[Available data streams](#available-data-streams)<br>
[Domains](#domains)<br>
[Files](#files)<br>
[Parameters](#parameters)<br>
[Known data issues](#known-data-issues)<br>
[References](#references)<br>
[More information](#more-information)<br>

## Overview

Bris is a machine-learned weather forecasting model that, given initial conditions from an NWP system, simulates the atmosphere forward in time. The model is trained on historical NWP analyses. The operational version of Bris closely resembles the work presented in Nordhagen et al. (2025). The model has a stretched grid, with high resolution (2.5 km) over a focus area and lower resolution (31 km) elsewhere.

Bris is run with two grid configurations. One instance has high resolution over the Nordics, and is initialized with MEPS and IFS analyses. A separate model has high resolution over the Arctic, and is initialized with Arome Arctic and IFS analyses. In the future, a single model with high resolution over both regions will be used operationally.

Bris is an auto-regressive model with a 6-hour timestep. This means it advances the weather based on the previous time step.  Bris uses graph neural networks (GNN), a flexible approach that allows the grid in the model to vary arbitrarily. The model first encodes the 100 weather parameters on the input grid to a hidden grid at a coarsers resolution (around 8 km over the focus area, and 100 km elsewhere on the globe). The gridpoints in the hidden mesh communicate with each other such that weather can propagate. Finally, the latent space parameters are decoded back to the output grid producing the same physical variables that went into the model. This completes one 6-hour timestep. To produce hourly output, Bris includes a temporal interpolator. This is also an ML model that is very similar in structure as the 6-hour Bris forecaster. The interpolator takes two timesteps 6-hours apart, and outputs values in between at an hourly resolution.

The model has 6 parameters on 13 pressure levels: u/v wind speed, temperature, specific humidity, geopotential, vertical wind speed and 12 surface/single-level parameters: skin temperature, 2m temperature, 2m dewpoint temperature, 10 m winds, surface pressure, mean sea-level pressure, .low/medium/high/total cloud area fraction, and total column integrated water. Additionally, it has 3 diagnostic variables (output variables that are not used as input variables to the model): precipitation amount and short/long downwelling radiation.

## Available data streams

Data from Bris is available in real-time and in our archive. The **real-time stream** contains the most recently produced (last 3 days) forecasts. Data in this folder is produced redundantly in two separate datahalls to ensure high availability.

At the moment, we have not set up archiving of operational runs. We have plans to rerun Bris in the past. THese will be available in the **rerun archive**.

The various data streams are summarized as follows:

* **Bris operational real-time**:
    * Availability: last 3 days
    * Forecasts runs every 3 hours
* **Bris rerun archive**:
    * Not available yet
    * Planned availability: 2020.02.01 - now
    * Forecasts available at 00Z, 06Z, 12Z, and 18Z.

## Domains

Bris is run for two domains: Nordic (same as the [MEPS](https://github.com/metno/NWPdocs/wiki/MEPS-dataset) domain) and Arctic (same as the [AROME Arctic](https://github.com/metno/NWPdocs/wiki/AROME-Arctic-dataset) domain).

## Files

The files are available through [https://thredds.met.no/thredds/metno.html](https://thredds.met.no/thredds/metno.html) under the folder called **Other forecasts/Bris**. See the [Data access](Data-access) page for information on how to download data.

Operational stream

Filename | Update freq | Members | Lead times | Variables
-- | -- | -- | -- | --
bris_det_2_5km_\<domain\>_\<timestamp\>.nc | 3h | 1 | Hourly to 114h | Surface + Pressure levels
bris_ens_2_5km_\<domain\>_\<timestamp\>.nc | 3h | 16 | Hourly to 90h | Surface
bris_ens_2_5km_\<domain\>_\<timestamp\>.nc | 12h | 30 | 6-hourly to 258h | Surface

where:
* timestamp = {year}{month}{day}T{hour}Z (UTC or Zulu Time Zone), e.g. 20200601T12Z; Year is a 4-digit number (e.g. 2022); month  is a 2-digit number (e.g. 02 for February); and day is a 2-digit number
* domain is one of "nordic" or "arctic".

An example of a HTTPS URL is: https://thredds.met.no/thredds/fileServer/bris_nordic_latest/bris_det_2_5km_nordic_20200601T12Z.nc. An example OpenDAP URL is: https://thredds.met.no/thredds/dodsC/bris_nordic_latest/bris_det_2_5km_nordic_20200601T12Z.nc.

## Parameters

### Surface parameters
* Surface variables: 2m temperature, 2m dewpoint, 10m winds components, MSLP, surface pressure, clouds (low, medium, high, total), short and longwave downwelling radiation, precipitation amount
* Pressure level variables: geopotential height, wind components (u, v, w), temperature, specific humidity. These variables are available on model levels  500, 700, 850, and 925 hPa.

|NetCDF name |Description|Units|
|------------|-----------|-----|
| air_pressure_at_sea_level | Instantaneous air pressure reduced to sea level. | pa|
| air_temperature_0m | Instantaneous temperature at 0 m. | K|
| air_temperature_2m | Instantaneous temperature at 2 m. | K|
| altitude | Altitude above sea-level of each grid cell |m|
| cloud_area_fraction | Fraction of sky covered by cloud. | 1|
| dew_point_temperature_2m | Instantaneous dew point temperature at 2 m. | K|
| high_type_cloud_area_fraction | TODO. | 1|
| integral_of_surface_downwelling_<br>shortwave_flux_in_air_wrt_time** | The time integral of incoming solar radiation at the surface over the hour leading up to the timestamp. The units are therefore W/m^2 s. |W s m⁻²|
| integral_of_surface_downwelling_<br>longwave_flux_in_air_wrt_time** | The time integral of long wave radiation at the surface over the hour leading up to the timestamp. The units are therefore W/m^2 s. |W s m⁻²|
| land_area_fraction | Fraction of each grid cell that is land (not sea) |1|
| low_type_cloud_area_fraction | TODO. | 1|
| medium_type_cloud_area_fraction | TODO. | 1|
| precipitation_amount_acc | Precipitation accumulated from the beginning of the forecast.|mm|
| relative_humidity_2m | Instantaneous relative humidity at 2 m. |1|
| surface_air_pressure | Instantaneous air pressure at surface. | pa|
| x_wind_10m | 10 minute average x-component of wind speed at 10m. |m/s|
| y_wind_10m | 10 minute average y-component of wind speed at 10m. |m/s|

(*) ["integral_of_Y_wrt_X"](https://cfconventions.org/Data/cf-standard-names/28/build/cf-standard-name-table.html) means int Y dX. The data variable should have an axis for X specifying the limits of the integral as bounds. "wrt" means with respect to. The surface called "surface" means the lower boundary of the atmosphere. "shortwave" means shortwave radiation. Downwelling radiation is radiation from above. It does not mean "net downward". Surface downwelling shortwave is the sum of direct and diffuse solar radiation incident on the surface, and is sometimes called "global radiation". When thought of as being incident on a surface, a radiative flux is sometimes called "irradiance". In addition, it is identical with the quantity measured by a cosine-collector light-meter and sometimes called "vector irradiance". In accordance with common usage in geophysical disciplines, "flux" implies per unit area, called "flux density" in physics.

(**) The model data sources for these variables are clearly identified in the attributes as `source_longwave_flux` and `source_shortwave_flux`

### Pressure-level parameters

|NetCDF name |Description|Units|
|------------|-----------|-----|
| air_temperature_pl | Instantaneous temperature at pressure level. | K |
| geopotential_pl | Geopotential at pressure level. | m^2/s^2 |
| specific_humidity_pl | Instantaneous temperature at pressure level. | kg/kg |
| x_wind_pl | 10 minute average x-component of wind speed at pressure level. | m/s |
| y_wind_pl | 10 minute average y-component of wind speed at pressure level. | m/s |
| vertical_velocity_pl | Instantaneous vertical wind speed at pressure level. | m/s |

## Known data issues

## Reference

E. M. Nordhagen, H. H. Haugen, A. F. S. Salihi, M. S. Ingstad, T. N. Nipen, I. A. Seierstad, I.-L. Frogner, M. C. A. Clare, S. Lang, M. Chantry, P. Dueben, and J. Kristiansen, 2025: High-Resolution Probabilistic Data-Driven Weather Modeling with a Stretched Grid. Preprint on arXiv, arXiv:2511.23043

## More information

You may find more information in the [open issues](https://github.com/metno/NWPdocs/issues) or [closed issues](https://github.com/metno/NWPdocs/issues?q=is%3Aissue+is%3Aclosed). If you want to contact us for something related to the dataset, we encourage you to open an [issue](https://github.com/metno/NWPdocs/issues). If you have any questions regarding the Bris datasets please use this email address:  bris[at]met[dot]no.