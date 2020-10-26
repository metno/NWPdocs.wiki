# Archive strategy for MEPS 




## 2020.02.03 - Current

The 4th of February 2020, MEPS changed the vil MEPS endre kjøremønster. Dette gjør at alle filer vil endres, og det blir endring i hva som arkiveres og hvordan. Det nye oppsettet kjører nå operasjonelt, og medfører at innholdet er endret under “MetCoOp Ensemble Prediction System (MEPS)” på https://thredds.met.no/thredds/metno.html.
Endringer i grove trekk

    Domenet blir 20% større
    Det kommer flere ensemble-medlemmer
    Extracted, full og sfx filer erstattes med:
        En deterministisk fil (_det_) med alle parametre som oppdateres hver 3. time (arkiveres)
        En “latest” fil med et lite utplukk parametre fra hele ensemblet som oppdateres hver eneste time (arkiveres ikke)
        En “subset” fil med en god del parametre fra hele ensemblet, oppdateres hver 3. time (arkiveres hver 6. time)
    Filer i latest-katalogen vil i stor grad endres til “ncml” filer. Disse kan ikke lenger lastes ned direkte, men må aksesseres via OPeNDAP. Ellers skal de fungere på samme måte som netcdf-filer, men er en overbygning som peker til flere nc-filer i bakgrunnen
    pp-filer utgår. For post prosesserte produkter henviser vi til yr-produksjonen under MET post-processed products Latest/
    Vi arkiverer ikke lenger all informasjon fra alle ensemblemedlemmer. Vi gjør et utplukk i en "subset" fil som arkiveres hver 6. time. Merk spesielt at informasjon på modellflater kun arkiveres for kontrollmedlemmet, ikke for hele ensemblet
    Parametere fra surfex vil få “SFX_” i starten av variabelnavnet

Hvorfor gjøres endringen

MEPS har frem til nå kjørt med 10 medlemmer med lange terminer fire ganger i døgnet (00,06,12,18). Dette har medført en ujevn fordeling av regneressurser på tungregnemaskinen gjennom døgnet. Derfor har man bestemt å endre til en mer kontinuerlig kjørerutine der det kjøres fem medlemmer hver time. Alle medlemmer kjøres med 66 timers prognoselengde, slik at ensemble-filene vil inneholde 30 medlemmer, der noen er lagget opptil 6 timer. Kontrollmedlemmet vil ikke være lagget. Med det økte antall medlemmer og domene er det ikke lenger mulig å arkivere like mye som vi gjør idag, derfor gjennomfører vi denne reorganiseringen.

## 2016.11.08 - 2020.02.03 
**Archive is purged after 16 months**<br>
After 16 months we remove most of the files from the archive. The most important parameters are gathered in "subset" files, similar to the ones produced in real time after 2020.02.04. Users who need more details need to download the files themselves before the 16 month deadline.



# Archive strategy for Arome Arctic


```python

```
