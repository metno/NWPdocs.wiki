Most Recent data and Operational archive
----------------------------------------
With reference to [Data organization](https://github.com/metno/NWPdocs/wiki/Data-organization-and-access), this section refers to _Latest_ and _Archive/Operational_ .

The model fields used in the post-processing are derived from MEPS model output.

Rerun version 1.0
-----------------

With reference to [Data organization](https://github.com/metno/NWPdocs/wiki/Data-organization-and-access), this section refers to _Rerun_version_1_ .

The model fields used in the post-processing are derived from different NWP model systems, depending on the time period.

| time period | background model | File type |
|:-----------:|:-----------------:|:---------:|
| 2016.11.08 - 2019.04.30 | MEPS (ensemble, 10 members) | [ meps_extracted_2_5km_<_date_>T<_hour_>Z.nc](http://thredds.met.no/thredds/catalog/meps25epsarchive/catalog.html) |
| 2014.06.18 - 2016.11.07 | MET AROME MetCoOp (deterministic) | [AROME_MetCoOp_<_hour_>_fp.nc_<_date_>](http://thredds.met.no/thredds/catalog/aromemetcoopstarc/catalog.html) |
| 2014.01.01 - 2014.06.17 | MET AROME MetCoOp (deterministic) | [arome_metcoop2_5km_<_date_>_<_hour_>.nc](http://thredds.met.no/thredds/catalog/aromemetcoopstarc/catalog.html) |
| 2013.09.17 - 2013.12.31 | MET AROME Norway (deterministic) | [AROME_Norway25_<_hour_>.nc_<_date_>](http://thredds.met.no/thredds/catalog/aromenorwayarchive/catalog.html) |