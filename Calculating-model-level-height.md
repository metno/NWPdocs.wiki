## Calculating model level height
Some files in e.g. [AROME-Arctic full files](https://thredds.met.no/thredds/dodsC/aromearcticarchive/2022/03/14/arome_arctic_full_2_5km_20220314T00Z.nc.html) have parameters on model levels, such as _"air\_temperature\_ml"_. The height of the model level is usually derived from the parameter _"geopotential\_ml"_, but some times this parameter might not be available. In the following we explain how to calculate this from available information in the file.

The model level coordinate is a hybrid that follows the ground near bottom, and gradually converts to pressure level coordinates higher in the atmosphere.
The height of each model level depends on place and time (weather). Originally, the matter is made more complicated since the pressure is given on “half-levels” whereas T, u, v and q are on full levels; however, in the NetCDF output all parameters are given on full levels so we avoid this complication.

Pressure on the different model levels is given by p = a0 + b0*ps where a0 and b0 are constants in the NetCDF-file, and ps is surface pressure.
Then one must integrate from ground up, approximately assuming hydrostatic balance (dp/dz = -air density * g).  The approximation of Z may be given by

![\begin{align*}
Z_k = Z_{k+1} + \frac{R T_k }{g} \cdot \ln \frac{p_{k+1}}{ p_k}
\end{align*}
](https://render.githubusercontent.com/render/math?math=%5Clarge+%5Ctextstyle+%5Cbegin%7Balign%2A%7D%0AZ_k+%3D+Z_%7Bk%2B1%7D+%2B+%5Cfrac%7BR+T_k+%7D%7Bg%7D+%5Ccdot+%5Cln+%5Cfrac%7Bp_%7Bk%2B1%7D%7D%7B+p_k%7D%0A%5Cend%7Balign%2A%7D%0A)

where k is level number, R=287.058 J/kg⋅K (specific gas constant for dry air), T is temperature in Kelvin (really virtual temperature, but T approximately) and p is pressure. The first Z from ground is of course 0.




```python




