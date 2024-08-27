We are planning an update to the AROME-Arctic EPS files, which will change the file name and format. <br> 
This change is scheduled **Tuesday 17th September.** <br>
If you are using these files, e.g. [arome_arctic_lagged_12_h_subset_2_5km_20240826T00Z.nc](https://thredds.met.no/thredds/catalog/aromearcticarchive/2024/08/26/catalog.html?dataset=aromearcticarchive/2024/08/26/arome_arctic_lagged_12_h_subset_2_5km_20240826T00Z.nc) or [arome_arctic_lagged_12_h_latest_2_5km_latest.nc](https://thredds.met.no/thredds/catalog/aromearcticlatest/latest/catalog.html?dataset=aromearcticlatest/latest/arome_arctic_lagged_12_h_latest_2_5km_latest.nc), please read on.<br><br> 

Previously, we only ran one control cycle every 3 hours. The lagged ensemble product was thus constructed as a 12-hour lagged product consisting of 4 control members. Now we will instead produce a 6-hour lagged product with 2 controls and 4 perturbed members.<br> 
Example of new arome-arctic subset file can be found here
[arome_arctic_lagged_6_h_subset_2_5km_20240826T00Z.nc](https://thredds.met.no/thredds/catalog/metusers/eivinds/arome_arctic_6memEPS/catalog.html?dataset=metusers/eivinds/arome_arctic_6memEPS/arome_arctic_lagged_6_h_subset_2_5km_20240826T00Z.nc) and [arome_arctic_lagged_6_h_latest_2_5km_latest.nc](https://thredds.met.no/thredds/catalog/metusers/eivinds/arome_arctic_6memEPS/catalog.html?dataset=metusers/eivinds/arome_arctic_6memEPS/arome_arctic_lagged_6_h_latest_2_5km_latest.nc)





Files will now be 6-hour lagged with 6 members instead of 12-hours with 4 members. The control member files will be unaffected.
Are anyone here using AA eps files in their production?
You can check e.g.
/lustre/storeB/users/eivinds/ecflowdata/products/arome_arctic/[arome_arctic_lagged_6_h_subset_2_5km_20240826T00Z.nc](http://arome_arctic_lagged_6_h_subset_2_5km_20240826t00z.nc/)ml
/lustre/storeB/users/eivinds/ecflowdata/immutable/arome_arctic/2024/08/26/arome_arctic_lagged_6_h_subset_2_5km_20240826T00Z.nc
If no one objects we will introduce the change shortly. If you require some time for adaptation let me know!