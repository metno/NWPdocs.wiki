## IMPORTANT - NEW ARCHIVE REGIME FROM 30. SEPTEMBER 
Due to limitations of scalability in the current archive strategy of MEPS, we need to change how archiving is done. <br>
We want to enforce the new regime for files produced after **September 30th 2023**. We strongly encourage users to adapt to this regime as soon as possible.<br> 
Please note that this is only affects the [MEPS Archive/](https://thredds.met.no/thredds/catalog/meps25epsarchive/catalog.html). The production folder [MEPS Latest/](https://thredds.met.no/thredds/catalog/mepslatest/catalog.html) stays unchanged. 

Test data here: [archive](https://thredds.met.no/thredds/catalog/metusers/eivinds/meps_new_archive/archive/2023/08/28/catalog.html)

* **No longer** archiving meps_det_\*.nc and meps_subset_\*.nc NetCDF-files
* Instead archive one NetCDF file per ensemble member, time step and level type
* Ncml-files available per cycle, member and level type
* No production of lagged-ensemble files, users must construct these themselves
* Transition period: meps_det_\*.nc and meps_subset_\*.nc NetCDF files will be available for 30 days before deletion. **This will be revised in 2024**

Users of meps_det_\*.nc should use:
* meps_det_sfc_\*.ncml for surface parameters
* meps_det_hl_\*.ncml for height level parameters
* meps_det_pl_\*.ncml for pressure level parameters
* meps_det_ml_\*.ncml for model level parameters

**Data examples:**<br>
If you want a control member surface parameter, e.g. 2m temperature from meps_det_20230828T06Z.nc, you should now use:<br>
[2023/](https://thredds.met.no/thredds/catalog/metusers/eivinds/meps_new_archive/archive/2023/catalog.html) -> [08/](https://thredds.met.no/thredds/catalog/metusers/eivinds/meps_new_archive/archive/2023/08/catalog.html) -> [28/](https://thredds.met.no/thredds/catalog/metusers/eivinds/meps_new_archive/archive/2023/08/28/catalog.html) -> [meps_det_sfc_20230828T06Z.ncml](https://thredds.met.no/thredds/catalog/metusers/eivinds/meps_new_archive/archive/2023/08/28/catalog.html?dataset=metusers/eivinds/meps_new_archive/archive/2023/08/28/meps_det_sfc_20230828T06Z.ncml) <br>
If you want data for a specific ensemble member, for instance pressure level for member 3 on 4 utc:<br>
[2023/](https://thredds.met.no/thredds/catalog/metusers/eivinds/meps_new_archive/archive/2023/catalog.html) -> [08/](https://thredds.met.no/thredds/catalog/metusers/eivinds/meps_new_archive/archive/2023/08/catalog.html) -> [28/](https://thredds.met.no/thredds/catalog/metusers/eivinds/meps_new_archive/archive/2023/08/28/catalog.html) -> [04/](https://thredds.met.no/thredds/catalog/metusers/eivinds/meps_new_archive/archive/2023/08/28/04/catalog.html) -> [meps_mbr003_pl_20230828T04Z.ncml](https://thredds.met.no/thredds/catalog/metusers/eivinds/meps_new_archive/archive/2023/08/28/04/catalog.html?dataset=metusers/eivinds/meps_new_archive/archive/2023/08/28/04/meps_mbr003_pl_20230828T04Z.ncml) <br> 
Or just time step 4 of that cycle; note that this is a normal NetCDF file which can be downloaded normally: <br>
[2023/](https://thredds.met.no/thredds/catalog/metusers/eivinds/meps_new_archive/archive/2023/catalog.html) -> [08/](https://thredds.met.no/thredds/catalog/metusers/eivinds/meps_new_archive/archive/2023/08/catalog.html) -> [28/](https://thredds.met.no/thredds/catalog/metusers/eivinds/meps_new_archive/archive/2023/08/28/catalog.html) -> [04/](https://thredds.met.no/thredds/catalog/metusers/eivinds/meps_new_archive/archive/2023/08/28/04/catalog.html) -> [member_03/](https://thredds.met.no/thredds/catalog/metusers/eivinds/meps_new_archive/archive/2023/08/28/04/member_03/catalog.html) -> [meps_pl_04_20230828T04Z.nc](https://thredds.met.no/thredds/catalog/metusers/eivinds/meps_new_archive/archive/2023/08/28/04/member_03/catalog.html?dataset=metusers/eivinds/meps_new_archive/archive/2023/08/28/04/member_03/meps_pl_04_20230828T04Z.nc)

If you want ensemble data **you must construct this yourselves**.

**New cleaning strategy with the new archive:** <br>
The main reason we change how we archive MEPS data is in order to have more flexible cleaning long term, to be able to have a sustainable archive over time.<br> 
We currently plan to keep the following after 16 months:
* det_sfc: Keep everything
* det_pl, det_hl: Keep 00,06,12,18z cycles
* det_ml: Keep only 00z cycle
* mbr_sfc, mbr_pl: There will be reduction of members archived, details not yet decided.



