## Calculating model level height
Some files in e.g. [AROME-Arctic full files](https://thredds.met.no/thredds/dodsC/aromearcticlatest/arome_arctic_full_2_5km_latest.nc.html) have parameters on model levels, such as _"air\_temperature\_ml"_. The height of the model level is usually derived from the parameter _"geopotential\_ml"_, but some times this parameter might not be available. In the following we explain how to calculate this yourselves from other information in the file.

The model level coordinate is a hybrid that follows the ground near bottom, and gradually converts to pressure level coordinates higher in the atmosphere.
The height of each model level depends on place and time (weather). Originally, the matter is made more complicated since the pressure is given on “half-levels” whereas <MATH>T</MATH>, $u$, $v$ and $q$ are on full levels; however, in the NetCDF output all parameters are given on full levels so we avoid this complication.



Pressure on the different model levels is given by

<MATH>p = a_0 + b_0*p_s</MATH>

where $a_0$ and $b_0$ are constants in the NetCDF-file, and $p_s$ is surface pressure. Then one must integrate from ground up, approximately assuming hydrostatic balance given by:

$\frac{dp}{dz} = - \rho * g $

where $\rho$ is air density, and $g$ is gravitational acceleration. Thus the approximation of $Z$ may be given by:

$Z_k = Z_{k+1} + (R \frac{T_k}{g})\ln (\frac{p_{k+1}}{p_{k}})$

where k is level number, $R = 287.058 \frac{J}{kg\cdot K}$ (Specific gas constant for dry air, given metric units), $T$ is temperature in Kelving (really virtual temperature, but T approximately) and $p$ is pressure. The first $Z$ from ground is of course $0$


```python

```
