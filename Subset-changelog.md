# 2018

## 2018-03-21: 06Z

- **Variable Added**: DSNOW_T_ISBA(time, ensemble_member, y, x)

      DSNOW_T_ISBA:units = "m"
      DSNOW_T_ISBA:long_name = "Snow_depth"
      DSNOW_T_ISBA:\_FillValue = -32767s
      DSNOW_T_ISBA:grid_mapping = "projection_lambert"
      DSNOW_T_ISBA:coordinates = "longitude latitude"
      DSNOW_T_ISBA:scale_factor = 0.001

- **Variable Renamed**: RSN_VEG1 is replaced by X001RSN_VEG1
- **Variable Renamed**: WSN_VEG1 is replaced by X001WSN_VEG1

# 2017

## 2017-09-07: 00Z

#### Dimension Extended: x = 739 is extended to x = 889

- **Variable Added**: integral_of_surface_downward_latent_heat_flux_wrt_time(time, height0, ensemble_member, y, x)

      integral_of_surface_downward_latent_heat_flux_wrt_time:\_FillValue = 9.96921e+36f
      integral_of_surface_downward_latent_heat_flux_wrt_time:long_name = "Accumulated surface latent heat flux"
      integral_of_surface_downward_latent_heat_flux_wrt_time:standard_name = "integral_of_surface_downward_latent_heat_flux_wrt_time"
      integral_of_surface_downward_latent_heat_flux_wrt_time:units = "W s/m^2"
      integral_of_surface_downward_latent_heat_flux_wrt_time:grid_mapping = "projection_lambert"
      integral_of_surface_downward_latent_heat_flux_wrt_time:coordinates = "longitude latitude"

## 2017-06-21: 06Z

#### Dimension Extended: Length of forecast time increased from 49 to 55 for members 2-9

## 2017-06-14: 06Z

#### Dimension Added: hybrid2 = 5

- **Variable Added**: hybrid2(hybrid2)

      hybrid2:standard_name = "atmosphere_hybrid_sigma_pressure_coordinate"
      hybrid2:formula = "p(n,k,j,i) = ap(k) + b(k)\*ps(n,j,i)"
      hybrid2:formula_terms = "ap: ap2 b: b2 ps: surface_air_pressure p0: p02"
      hybrid2:long_name = "atmosphere_hybrid_sigma_pressure_coordinate"
      hybrid2:positive = "down"
- **Variable Added**: ap2(hybrid2)

      ap2:units = "Pa"

- **Variable Added**: b2(hybrid2)

      b2:units = "1"

- **Variable Added**: p02()

      p02:units = "Pa"

- **Variable Added**: geopotential_ml(time,hybrid2,ensemble_member,y,x)

      geopotential_ml:\_FillValue = -2147483647
      geopotential_ml:long_name = "Geopotential model levels"
      geopotential_ml:standard_name = "geopotential"
      geopotential_ml:units = "m^2/s^2"
      geopotential_ml:grid_mapping = "projection_lambert"
      geopotential_ml:coordinates = "longitude latitude"
      geopotential_ml:scale_factor = 0.001

# 2016

## 2016-12-15

- **Attribute Added**: ensemble_member:\_CoordinateAxisType = "Ensemble"

## 2016-12-01
- **Attribute Removed**: atmosphere_as_single_layer:units = "m"
- **Attribute Added**: atmosphere_as_single_layer:positive = "up"


## 2016-11-10: 12Z

- **Variable Removed**: snow_density_nature(time, height0, ensemble_member, y, x)

      snow_density_nature:\_FillValue = 9.96921e+36f
      snow_density_nature:long_name = "Snow density 1-layer over nature"
      snow_density_nature:standard_name = "snow_density"
      snow_density_nature:units = "kg/m^3"
      snow_density_nature:grid_mapping = "projection_lambert"
      snow_density_nature:coordinates = "longitude latitude"


- **Variable Added**: RSN_VEG1(time,ensemble_member,y,x)

      RSN_VEG1:units = "kg/m3"
      RSN_VEG1:standard_name = "snow_density"
      RSN_VEG1:long_name = "Snow_density_layer_1"
      RSN_VEG1:\_FillValue = -32767s
      RSN_VEG1:grid_mapping = "projection_lambert"
      RSN_VEG1:coordinates = "longitude latitude"
      RSN_VEG1:scale_factor = 0.005
      RSN_VEG1:add_offset = 200.

    - Variable added to replace the removed snow_density_nature
    - Changed datatype from _float_ to _short_

- **Variable Added**: WSN_VEG1(time, ensemble_member, y, x)

      WSN_VEG1:units = "kg/m2"
      WSN_VEG1:standard_name = "liquid_water_content_of_surface_snow"
      WSN_VEG1:long_name = "Snow_Water_Equivalent_layer_1"
      WSN_VEG1:\_FillValue = -32767s
      WSN_VEG1:grid_mapping = "projection_lambert"
      WSN_VEG1:coordinates = "longitude latitude"
      WSN_VEG1:scale_factor = 0.2

- **Variable Added**: TICE_01(time, ensemble_member, y, x)

      TICE_01:standard_name = "sea_ice_temperature"
      TICE_01:long_name = "Sea_ice_temperature_in_layer_1"
      TICE_01:\_FillValue = -32767s
      TICE_01:grid_mapping = "projection_lambert"
      TICE_01:coordinates = "longitude latitude"
      TICE_01:scale_factor = 0.01
      TICE_01:add_offset = 273.15

- **Variable Added**: TICE_02(time, ensemble_member, y, x)

      TICE_02:standard_name = "sea_ice_temperature"
      TICE_02:long_name = "Sea_ice_temperature_in_layer_2"
      TICE_02:\_FillValue = -32767s
      TICE_02:grid_mapping = "projection_lambert"
      TICE_02:coordinates = "longitude latitude"
      TICE_02:scale_factor = 0.01
      TICE_02:add_offset = 273.15

- **Variable Added**: SIC(time, ensemble_member, y, x)

      SIC:standard_name = "sea_ice_area_fraction"
      SIC:long_name = "Sea_ice_fraction"
      SIC:\_FillValue = -32767s
      SIC:grid_mapping = "projection_lambert"
      SIC:coordinates = "longitude latitude"
      SIC:scale_factor = 0.0001

#### Dimension Removed:  height15
- **Variable Removed**: height15(height15)

      height15:description = "height above ground"
      height15:long_name = "height"
      height15:positive = "up"
      height15:units = "m"


- **Variable Removed**: surface_roughness_length_for_heat_in_air(time,height15,ensemble_member,y,x)

      surface_roughness_length_for_heat_in_air:\_FillValue = 9.96921e+36f
      surface_roughness_length_for_heat_in_air:long_name = "Surface thermal roughness length"
      surface_roughness_length_for_heat_in_air:standard_name = "surface_roughness_length_for_heat_in_air"
      surface_roughness_length_for_heat_in_air:units = "m"
      surface_roughness_length_for_heat_in_air:grid_mapping = "projection_lambert"
      surface_roughness_length_for_heat_in_air:coordinates = "longitude latitude"

- **Variable Added**: Z0H(time,ensemble_member,y,x)

      Z0H:units = "m"
      Z0H:long_name = "Roughness_Length_For_Heat"
      Z0H:grid_mapping = "projection_lambert"
      Z0H:coordinates = "longitude latitude"
      Z0H:scale_factor = 1.e-05

    - Variable added to replace the removed surface_roughness_length_for_heat_in_air
    - Changed datatype from _float_ to _short_


#### Dimension Removed: 	height7
- **Variable Removed**: height7(height7)

      height7:description = "height above ground"
      height7:long_name = "height"
      height7:positive = "up"
      height7:units = "m"

- **Variable Removed**: surface_roughness_length(time,height7,ensemble_member,y,x)

      surface_roughness_length:\_FillValue = 9.96921e+36f
      surface_roughness_length:long_name = "Surface roughness length"
      surface_roughness_length:standard_name = "surface_roughness_length"
      surface_roughness_length:units = "m"
      surface_roughness_length:grid_mapping = "projection_lambert"
      surface_roughness_length:coordinates = "longitude latitude"

- **Variable Added**: Z0(time, ensemble_member, y, x)

      Z0:units = "m"
      Z0:long_name = "Roughness_Length_For_Momentum"
      Z0:grid_mapping = "projection_lambert"
      Z0:coordinates = "longitude latitude"
      Z0:scale_factor = 0.0001

    - Variable added to replace the removed surface_roughness_length
    - Changed datatype from _float_ to _short_

#### Dimension Removed:	mean_sea_level = 1

- **Variable Removed**: mean_sea_level(mean_sea_level)

      mean_sea_level:description = "mean sea level"
      mean_sea_level:long_name = "mean_sea_level"
      mean_sea_level:positive = "up"
      mean_sea_level:units = "m"

- **Variable Removed**: sea_surface_temperature(time, mean_sea_level, ensemble_member, y, x)

      sea_surface_temperature:\_FillValue = 9.96921e+36f
      sea_surface_temperature:long_name = "Sea Surface Temperature (SST)"
      sea_surface_temperature:standard_name = "sea_surface_temperature"
      sea_surface_temperature:units = "K"
      sea_surface_temperature:grid_mapping = "projection_lambert"
      sea_surface_temperature:coordinates = "longitude latitude"

- **Variable Added**: SST(time, ensemble_member,y,x)

      SST:units = "K"
      SST:standard_name = "sea_surface_temperature"
      SST:long_name = "Sea Surface Temperature (SST)"
      SST:\_FillValue = -32767s
      SST:grid_mapping = "projection_lambert"
      SST:coordinates = "longitude latitude"
      SST:scale_factor = 0.002
      SST:add_offset = 273.15

  - Variable added to replace the removed sea_surface_temperature
  - Changed datatype from _float_ to _short_