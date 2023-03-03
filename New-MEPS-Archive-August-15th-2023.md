# MEPS Archive files to be changed August 15th 2023
Due to limitations of scalability in current archive strategy of MEPS, we will change how archiving is done, starting on **August 15th 2023**.<br>
Previously, we archived typically a "det" file for the control run and a "subset" file which contained ensemble data for a selected number of parameters. This will fundamentally change. Going forwards, we will instead split up, and **archive each member separately**. Further, we will split so there is one file per hour, and one file per level type. We will enable ncml-overbinding so you will have one file per cycle, member and level type. However, we will **no longer provide lagged ensemble products**. These will have to be produced by the user utilising the data available. All the data required to do so will be available.

Test data: <br>
https://thredds.met.no/thredds/catalog/metusers/eivinds/meps_new_archive/archive/catalog.html <br>
**File names and directory structures are temporary and subject to change. Final version ready latest April 18th**

    meps_det_sfc_20230228T03Z.ncml -> Control member for 03 cycle, single surface parameters
    meps_det_hl_20230228T03Z.ncml  -> Control member for 03 cycle, height level parameters
    meps_det_pl_20230228T03Z.ncml  -> Control member for 03 cycle, pressure level parameters
    meps_det_ml_20230228T03Z.ncml  -> Control member for 03 cycle, model level parameters
    meps_mbr003_sfc_20230228T04Z.ncml -> Perturbed member nr 03 for 04 cycle, single surface parameters
    (..)
    meps_mbrxxx_levtype_yyyymmddThhZ.ncml 

Some notes:
* For control members, we archive all parameters as before. For perturbed members, we only archive a subset of the parameters, similar to what was in the subset file before. However, since we do not do lagged products, we now have an added benefit of **providing all 0-66 time steps for all members**.
* Cleaning of e.g. model level files and some of the members  will be done over time, **we will not keep everything indefinitely**. Details to come later
* There will be a transition period. We will **keep the current subset files for 30 days** in the archive before being removed. We will also rewrite the entire archive to fit the new archive regime as far as we can, details to be decided later. (We are not able to fully move to new system since the lagged files do not contain all necessary information for all time steps)


