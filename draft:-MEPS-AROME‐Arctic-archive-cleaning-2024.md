# DRAFT
As previously stated [here](https://github.com/metno/NWPdocs/wiki/New-MEPS-Archive-2023), we need to enforce cleaning of the MEPS and AROME-Arctic archive. The cleaning regime will be in effect from **Tuesday 10th December 2024.** <br><br> 

This effects data under [MEPS archive on thredds](https://thredds.met.no/thredds/catalog/meps25epsarchive/catalog.html) and [AROME-Arctic archive on thredds](https://thredds.met.no/thredds/catalog/aromearcticarchive/catalog.html) <br> 
The following cleaning will be applied: 

## MEPS
### Cleaning after 30 days
- Deterministic NetCDF files e.g. meps_det_2_5km_yyyymmddThhZ.nc (already in effect) <br><br>

### Cleaning strategy after 16 months
- meps_det_sfc*.ncml, meps_det_pl*.ncml, meps_det_hl*.ncml: Keep 00,06,12,18 cycles (remove 03,09,15,21)
- meps_det_ml*.ncml: Keep only 00 cycle

#### Reduction of ensemble members
We keep half the number of ensemble members. The foll