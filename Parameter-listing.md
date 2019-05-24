
| count |        name         |   units |    variable name     | obs |
|-------|:-------------------:|:-------:|:--------------------:|:---:|
| 1     | 2 metre temperature     |    K    |   air_temperature_2m |  x  |
| 2     | total precipitation     |  Kg/m^2 | precipitation_amount |  x  |
| 3     | Mean sea level pressure | Pa      | air_pressure_at_sea_level | |
| 4     | Total cloud cover       | (0-1)   | cloud_area_fraction | |
| 5     | Mean surface downward   | W s/m^2 | integral_of_surface_downwelling_ | |
|       | solar radiation flux (*) |        | shortwave_flux_in_air_wrt_time | |
| 6     | 2 metre Relative humidity | % | relative_humidity_2m | |
| 7     | 10 metre wind     | m/s | x_wind_10m | |
|       | easting component |     |            | |
| 8     | 10 metre wind     | m/s | y_wind_10m | |
|       | northing component|     |            | |

(*) ["integral_of_Y_wrt_X"](http://cfconventions.org/Data/cf-standard-names/28/build/cf-standard-name-table.html) means int Y dX. The data variable should have an axis for X specifying the limits of the integral as bounds. "wrt" means with respect to. The surface called "surface" means the lower boundary of the atmosphere. "shortwave" means shortwave radiation. Downwelling radiation is radiation from above. It does not mean "net downward". Surface downwelling shortwave is the sum of direct and diffuse solar radiation incident on the surface, and is sometimes called "global radiation". When thought of as being incident on a surface, a radiative flux is sometimes called "irradiance". In addition, it is identical with the quantity measured by a cosine-collector light-meter and sometimes called "vector irradiance". In accordance with common usage in geophysical disciplines, "flux" implies per unit area, called "flux density" in physics.