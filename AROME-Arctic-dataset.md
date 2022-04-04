[AROME-Arctic changelog](#arome-arctic-changelog)

Duplicate info from https://github.com/metno/NWPdocs/wiki/MEPS-dataset

## About AROME-Arctic
[About AROME-Arctic](https://www.met.no/en/projects/The-weather-model-AROME-Arctic)


## 2022.03.15 (AROME-Arctic production change)
AROME-Arctic production is changed to more closely mirror the file structure of MEPS. Please see more details here: https://status.met.no/incidents/9c3b4lkqy77r

## 2021.05.05 (AROME-Arctic upgraded to cy43)
AROME-Arctic will upgrade to cy43 on 05. May 2021 from the 06z cycle. This will have some minor impacts on forecast quality. More details on the upgrade and meteorological impacts are in line with the documentation from MEPS which are described [here](https://github.com/metno/NWPdocs/blob/master/documents/MEPS_update_cy43.pdf). For AROME-Arctic, the changes in output files are as follows:
* surfex: Several parameters added
* extracted: The parameters atmosphere_convective_inhibition_old and specific_convective_available_potential_energy_old are removed, and atmosphere_convective_inhibition and specific_convective_available_potential_energy are added
* full: atmosphere_convective_inhibition and specific_convective_available_potential_energy are removed from this file and moved to extracted

## 2021.03.23 (MEPS upgraded to cy43)
MEPS will upgrade to cy43 on March 23rd 2021. This will have some minor impacts on forecast quality. More details on the upgrade and meteorological impacts are described [here](https://github.com/metno/NWPdocs/blob/master/documents/MEPS_update_cy43.pdf).  In case of extreme weather, the upgrade will be postponed.

## 2020.02.03 - Current (MEPS)

Fra 4. februar 2020 endret MEPS kjøremønster. Dette medførte at filer ble endret, og det ble endring i hva som arkiveres og hvordan. <br><br>
**Endringer i grove trekk**
* Domenet blir 20% større
* Det kommer flere ensemble-medlemmer
* Extracted, full og sfx filer erstattes med:
  * En deterministisk fil (_det_) med alle parametre som oppdateres hver 3. time (arkiveres)
  * En “latest” fil med et lite utplukk parametre fra hele ensemblet som oppdateres hver eneste time (arkiveres ikke)
  * En “subset” fil med en god del parametre fra hele ensemblet, oppdateres hver 3. time (arkiveres hver 6. time)
* Filer i latest-katalogen vil i stor grad endres til “ncml” filer. Disse kan ikke lenger lastes ned direkte, men må aksesseres via OPeNDAP. Ellers skal de fungere på samme måte som netcdf-filer, men er en overbygning som peker til flere nc-filer i bakgrunnen
* pp-filer utgår. For post prosesserte produkter henviser vi til yr-produksjonen under MET post-processed products [Latest/](https://thredds.met.no/thredds/catalog/metpplatest/catalog.html) 
* Vi arkiverer ikke lenger all informasjon fra alle ensemblemedlemmer. Vi gjør et utplukk i en "subset" fil som arkiveres hver 6. time. Merk spesielt at informasjon på modellflater kun arkiveres for kontrollmedlemmet, ikke for hele ensemblet
* Parametere fra surfex vil få “SFX_” i starten av variabelnavnet

**Hvorfor gjøres endringen?**<br>
MEPS har frem til nå kjørt med 10 medlemmer med lange terminer fire ganger i døgnet (00,06,12,18). Dette har medført en ujevn fordeling av regneressurser på tungregnemaskinen gjennom døgnet. Derfor har man bestemt å endre til en mer kontinuerlig kjørerutine der det kjøres fem medlemmer hver time. Alle medlemmer kjøres med 66 timers prognoselengde, slik at ensemble-filene vil inneholde 30 medlemmer, der noen er lagget opptil 6 timer. Kontrollmedlemmet vil ikke være lagget. Med det økte antall medlemmer og domene er det ikke lenger mulig å arkivere like mye som vi gjør idag, derfor gjennomfører vi denne reorganiseringen.
