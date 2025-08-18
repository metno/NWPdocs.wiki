<br><br><br>
**This information is consolidated and moved to a new page. Please go [here](https://github.com/metno/NWPdocs/wiki/MEPS-AA-archive-strategy) for updated information.**
<br><br><br><br><br><br>

As previously stated [here](https://github.com/metno/NWPdocs/wiki/New-MEPS-Archive-2023), we need to enforce cleaning of the MEPS archive. At the same time, we introduce the same archive regime in AROME-Arctic as in MEPS. <br>
The cleaning regime will be in effect from **Tuesday 10th December 2024.** <br>

This effects data under [MEPS archive on thredds](https://thredds.met.no/thredds/catalog/meps25epsarchive/catalog.html) and [AROME-Arctic archive on thredds](https://thredds.met.no/thredds/catalog/aromearcticarchive/catalog.html) <br> 
The following cleaning will be applied: 

## MEPS
### No archive of EPS files
- Subset files will **no longer** be produced. e.g. meps_lagged_6_h_subset_2_5km_yyyymmddThhZ.nc. These are already cleaned after 30 days, but from now, they will **not be produced at all.** If you need lagged EPS products, please look at the ncml files produced under https://thredds.met.no/thredds/catalog/mepslatest/catalog.html

### Cleaning after 30 days
- Deterministic NetCDF files e.g. meps_det_2_5km_yyyymmddThhZ.nc (already in effect) <br><br>

### Cleaning strategy after 16 months
- meps_det_sfc*.ncml, meps_det_pl*.ncml, meps_det_hl*.ncml: Keep 00,06,12,18 cycles (remove 03,09,15,21)
- meps_det_ml*.ncml: Keep only 00 cycle

#### Reduction of ensemble members
We reduce number of ensemble members by half, such that for cycles 00,06,12,18 there will be 15 lagged members available. Thus we will keep:<br>
5 members from cycles 04,05,06Z, 10,11,12Z, 16,17,18Z, and 22,23,00Z.

#### Reduced time steps for pl fields
For pressure level files, we will reduce the number of time steps available. We will keep: <br>
00,01,02,..,24,27,30,..,66 for cycles on 00,06,12,18 <br> 
00,01,02,..,24, (27,30,..,66)+offset for other cycles such that they correspond with times on main cycles <br>  


## AROME-Arctic
As described [here](https://github.com/metno/NWPdocs/wiki/New-MEPS-Archive-2023) we will introduce a similar archiving methodology for AROME-Arctic. Test files will be available in good time before December. 