## Calculating model level height
Some files in e.g. [AROME-Arctic full files](https://thredds.met.no/thredds/dodsC/aromearcticlatest/arome_arctic_full_2_5km_latest.nc.html) have parameters on model levels, such as "air_temperature_ml". The height of the model level is usually derived from the parameter "geopotential_ml", but some times this parameter might not be available. In the following we explain how to calculate this yourselves from other information in the file.

The model level coordinate is a hybrid that follows the ground near bottom, and gradually converts to pressure level coordinates higher in the atmosphere.
The height of each model level depends on place and time (weather). The matter is made more complicated since the pressure is given on “half-levels” whereas T, u, v and q are on full levels.

Pressure on the different model levels is given by p = a0 + b0*ps where a0 and b0 are constants in the NetCDF-file, and ps is surface pressure.
Then one must integrate from ground up, approximately assuming hydrostatic balance (dp/dz = -air density * g), the approximation of Z on half levels may be given by
Z[k-1/2] = Z[k+1/2] +  (R x T[k] / g) x ln(p[k+1/2]/p[k-1/2])
where k is level number, R=8.314 J/molK (gas constant), T is temperature in Kelvin (really virtual temperature, but T approximately) and p is pressure. The first Z from ground is of course 0.

Finally, we do the approximation Z[k] = (Z[k-1/2] + Z[k+1/2])/2 . 
Illustration of the problem is here: 

![hybridkoordinater](https://github.com/metno/NWPdocs/blob/master/vertikal.jpg)