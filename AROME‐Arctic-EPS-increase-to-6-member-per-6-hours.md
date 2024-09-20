We are planning an update to the AROME-Arctic EPS files, which will change the file name and format. <br> 
This change is scheduled **Tuesday 24th September 2024.** <br>
The following files, and all similar files with "_12_h" in the file name, will **no longer** be produced:<br>
[arome_arctic_lagged_12_h_subset_2_5km_20240826T00Z.nc](https://thredds.met.no/thredds/catalog/aromearcticarchive/2024/08/26/catalog.html?dataset=aromearcticarchive/2024/08/26/arome_arctic_lagged_12_h_subset_2_5km_20240826T00Z.nc) (from 17. September onward) <br>  [arome_arctic_lagged_12_h_latest_2_5km_latest.nc](https://thredds.met.no/thredds/catalog/aromearcticlatest/latest/catalog.html?dataset=aromearcticlatest/latest/arome_arctic_lagged_12_h_latest_2_5km_latest.nc) <br><br> 

Previously, we only ran one control cycle every 3 hours. The lagged ensemble product was thus constructed as a 12-hour lagged product consisting of 4 control members. Now we will instead produce a 6-hour lagged product with 2 controls and 4 perturbed members. Thus file naming and dimensions in the output files will change! <br><br> 
Example of **new** arome-arctic subset file can be found here <br>
[arome_arctic_lagged_6_h_subset_2_5km_20240826T00Z.nc](https://thredds.met.no/thredds/catalog/metusers/eivinds/arome_arctic_6memEPS/catalog.html?dataset=metusers/eivinds/arome_arctic_6memEPS/arome_arctic_lagged_6_h_subset_2_5km_20240826T00Z.nc) and <br>
[arome_arctic_lagged_6_h_latest_2_5km_latest.nc](https://thredds.met.no/thredds/catalog/metusers/eivinds/arome_arctic_6memEPS/catalog.html?dataset=metusers/eivinds/arome_arctic_6memEPS/arome_arctic_lagged_6_h_latest_2_5km_latest.nc) <br>

At the same time, we stop archiving lagged vc-files such as <br> 
[arome_arctic_lagged_12_h_vc_2_5km_20240826T00Z.nc](https://thredds.met.no/thredds/catalog/aromearcticarchive/2024/08/26/catalog.html?dataset=aromearcticarchive/2024/08/26/arome_arctic_lagged_12_h_vc_2_5km_20240826T00Z.nc). <br>
Going forward, we will only archive the deterministic vc-file, e.g. <br>
[arome_arctic_det_vc_2_5km_20240826T00Z.nc](https://thredds.met.no/thredds/catalog/metusers/eivinds/arome_arctic_6memEPS/catalog.html?dataset=metusers/eivinds/arome_arctic_6memEPS/arome_arctic_det_vc_2_5km_20240826T00Z.nc)
<br>

Please prepare your routines for the update happening on **Tuesday 24th September 2024.**