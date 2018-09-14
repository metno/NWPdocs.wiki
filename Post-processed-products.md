Overview
--------

MET post-processed products consists of products that describe the weather in the past (analyses) and our best estimate of the weather in the future (forecasts). The products integrate output from MetCoOp Ensemble Prediction System (MEPS) as well as measurements from professional stations, citizen stations, and radar.

MET Analysis Nordic is the analysis product, which contains the weather for a given hour. MET Forecast Nordic is the most up-to-date forecast for the next 60 hours. Both datasets are updated every hour as new observations and model fields become available. The datasets cover Norway, Denmark, Sweden, Finland, and part of the Baltic countries.

The temperature field is fully tested and is used operationally on yr.no. The precipitation and wind fields are currently in test production. The remaining fields are identical to the model output, except resampled at 1 km.

Parameters
----------
Here are the variables that are available in the dataset. The starting point is the raw model output at 2.5 km resolution, which is then downscaled to 1km and then in some cases bias-corrected using observations.


|NetCDF name                       | Description
|--------------------------------- | ------------------------------------------------------------------------ |
| air_temperature_2m               | Instantaneous temperature at 2 m. Downscaling from 2.5 km to 1 km using elevation gradient approach. Bias-correction using optimal interpolation observations from Netatmo, WMO-stations from MET and FMI, Bergensværet, Norwegian road authority, and other non-WMO stations in Norway. Forecast correction using a weighted average of recent temperature biases. |
| precipitation_amount | **Test product**. Precipitation accumulated over the hour leading up to the timestamp. Nearest neighbour downscaling. Bias-correction using observations from Netatmo, WMO-stations from MET and FMI, non-WMO stations in Norway, and radar. No forecast correction.|
| x_wind_10m | **Test product**. 10 minute average x-component (relative to the lambert projection) of wind at 10m. Downscaling using an elevation gradient method |
| y_wind_10m | **Test product**. 10 minute average y-component (relative to the lambert projection) of wind at 10m.Downscaling using an elevation gradient method |
| relative_humidity_2m | Instantaneous relative humidity at 2 m. Nearest neighbour. |
| air_pressure_at_sea_level | Instantaneous air pressure reduced to sea level. Nearest neighbour. |
| integral_of_surface_downwelling_shortwave_flux_in_air_wrt_time | The time integral of incoming solar radiation at the surface over the hour leading up to the timestamp. The units are therefore W/m^2 s. Nearest neighbour. |
| cloud_area_fraction | Fraction of sky covered by cloud. Nearest neighbour. |

Archive
-------

The operational archive contains the analyses that were produced operationally at the time. The “Rerun version 1” folder will contain analyses for a 6 year period (Autumn 2012 to Autumn 2018).

More information
----------------

Ivar Seierstad (ivaras@met.no)
Thomas Nipen (thomasn@met.no)
Cristian Lussana (cristianl@met.no)
