# Archive strategy for MEPS and AROME-Arctic data
## Archive structure
MEPS and AROME-Arctic follow a similar archive pattern. The link for the respective archives are [MEPS](https://thredds.met.no/thredds/catalog/meps25epsarchive/catalog.html) and [AROME-Arctic](https://thredds.met.no/thredds/catalog/aromearcticarchive/catalog.html). <br>
Taking MEPS as example, the archive structure is as follows: <br>

Each day we produce a set of NetCDF files per member, level type and time step. The easiest way to access these is through ncml files, e.g. for https://thredds.met.no/thredds/catalog/meps25epsarchive/2025/08/01/catalog.html: <br>

For each **control cycle** (hh=00,03,..,21):
* meps_det_sfc_20250801ThhZ.ncml -> Surface parameters
* meps_det_pl_20250801ThhZ.ncml -> Pressure level parameters
* meps_det_ml_20250801ThhZ.ncml -> Model level parameters
* meps_det_hl_20250801ThhZ.ncml -> Height level parameters <br><br>
These point to files under subfolders, e.g. 
* meps_det_sfc_20250801T00Z.ncml -> 00/member_00/meps_sfc_*_20250801T00Z.nc <br>
Thus, you have available files for each time step as NetCDF files, if you prefer to use those directly instead of the ncml files. <br><br>
For each **perturbed member** (hh=00,01,02,..,23, ensemble_member=0,1,2,..14) you will find ncml files under each respective folder, i.e. for member 13 which is produced on cycle 01: 
* 01/meps_mbr013_sfc_20250801T01Z.ncml -> 01/member_13/meps_sfc_*_20250801T00Z.nc <br>
Note that we archive much fewer parameters on perturbed members than on the control member. For instance there are no model level parameters on perturbed members.


## Cleaning strategy
Due to space restrictions, we do a routine thinning of old data in the archive.<br>
This strategy applies to both MEPS and AROME-Arctic, though MEPS is taken as example below.

### Cleaning after 30 days
- Deterministic NetCDF files e.g. meps_det_2_5km_yyyymmddThhZ.nc are produced routinely. These are not kept long term, but removed after 30 days. <br>

### Cleaning after 16 months
- meps_det_sfc*.ncml, meps_det_pl*.ncml, meps_det_hl*.ncml: We keep 00,06,12,18 cycles but remove the intermediate cycles 03,09,15,21.
- meps_det_ml*.ncml: Keep only 00 cycle

#### Reduction of ensemble members
We reduce number of ensemble members by half, such that for cycles 00,06,12,18 there will be 15 lagged members available. Thus we will keep:<br>
5 members from cycles 04,05,06Z, 10,11,12Z, 16,17,18Z, and 22,23,00Z.

#### Reduced time steps for pl fields
For pressure level files, we will reduce the number of time steps available. **(not yet in effect)** We will keep: <br>
00,01,02,..,24,27,30,..,66 for cycles on 00,06,12,18 <br> 
00,01,02,..,24, (27,30,..,66)+offset for other cycles such that they correspond with times on main cycles <br>  

## History 
The current archive strategy affects data from 01. October 2023. Before this, please consult the https://github.com/metno/NWPdocs/wiki/MEPS-dataset#meps-changelog

