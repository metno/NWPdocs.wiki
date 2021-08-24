**To be updated**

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

***


air_temperature_2m: instantaneous (?) temperature at the timestamp
air_temperature_pl: pressure levels. The levels are defined in the variable ``pressure``

precipitation_amount_min: Neighbourhood minimum

"time","x", "y", "latitude", "longitude", "projection"