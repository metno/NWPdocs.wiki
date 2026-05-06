[About AROME-Arctic](#about-arome-arctic) <br>
[AROME-Arctic file overview](#arome-arctic-file-overview) <br>
[AROME-Arctic parameters](#arome-arctic-parameters) <br>
[Archive strategy](#arome-arctic-archive-strategy) <br>
[Differences between MEPS and AROME-Arctic](https://github.com/metno/NWPdocs/wiki/MEPS-dataset#differences-between-meps-and-arome-arctic) <br>
[Domains](#domains) <br>
[AROME-Arctic Changelog](#arome-arctic-changelog)


## About AROME-Arctic
There is a dedicated AROME-Arctic page on met.no: [About AROME-Arctic](https://www.met.no/en/projects/The-weather-model-AROME-Arctic)


## AROME-Arctic file overview
These files are very similar to the MEPS production described [here](https://github.com/metno/NWPdocs/wiki/MEPS-dataset#meps-file-overview)


## AROME-Arctic parameters
Please see the [MEPS description](https://github.com/metno/NWPdocs/wiki/MEPS-dataset#meps-parameters)


## AROME-Arctic archive strategy
Please see the [MEPS/AA archive strategy](https://github.com/metno/NWPdocs/wiki/MEPS-AA-archive-strategy) page which also details the cleaning strategy of old data in the archive.


## Domains
Here are shown the domains for the different model outputs: 

![DomainMap](images/domainsshort.png)

Framed by the Blue contour is Arome Arctic, Green is MEPS, and Red  is the YR-product domain (Accessible as Postproduced).


## AROME-Arctic changelog
### 2025.09.23 (cy46)
AROME-Arctic is now updated to cy46 (https://status.met.no/incidents/t53jcy8ld6n4), with updated surface physics, many soil and snow layers, and explicit representation of the vegetation.

### 2024.12.10 (New archive regime)
AROME-Arctic will adapt the archive regime used in MEPS. More details [here](https://github.com/metno/NWPdocs/wiki/Updates-to-MEPS-and-AROME%E2%80%90Arctic-archive-and-cleaning-2024)

### 2024.09.24 (AROME-Arctic EPS update to 6 members/6 hours)
The AROME-Arctic EPS system will increase number of members and change file name! [More details here.](https://github.com/metno/NWPdocs/wiki/AROME‐Arctic-EPS-increase-to-6-member-per-6-hours)

### 2022.03.15 (AROME-Arctic production change)
AROME-Arctic production is changed to more closely mirror the file structure of MEPS. Please see more details here: https://status.met.no/incidents/9c3b4lkqy77r

### 2021.05.05 (AROME-Arctic upgraded to cy43)
AROME-Arctic will upgrade to cy43 on 05. May 2021 from the 06z cycle. This will have some minor impacts on forecast quality. More details on the upgrade and meteorological impacts are in line with the documentation from MEPS which are described [here](https://github.com/metno/NWPdocs/blob/master/documents/MEPS_update_cy43.pdf). For AROME-Arctic, the changes in output files are as follows:
* surfex: Several parameters added
* extracted: The parameters atmosphere_convective_inhibition_old and specific_convective_available_potential_energy_old are removed, and atmosphere_convective_inhibition and specific_convective_available_potential_energy are added
* full: atmosphere_convective_inhibition and specific_convective_available_potential_energy are removed from this file and moved to extracted

## References