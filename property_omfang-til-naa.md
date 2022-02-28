> Denne siden er en del av [[Liste over properties/egenskaper i Grep|liste_properties]]

# ~~"omfang-til-naa"~~ | 
## Utgår ved neste versjon (expiring / obsoleting)

### Definisjon, "omfang-til-naa" | Definition, "based-on"
-  @nob: "omfang-til-naa": ~~_Egenskap for fagkode for å angi hvor mange timer (60 min.-enheter) som eleven hittil har oppnådd ved avbrutt flerårig fag_~~
- @eng: ~~"extent-so-far": _Attribute for "fagkode" (subject code) to specify how many hours (units of 60 minutes) which the student has so far obtained by interrupted multiannual subjects_~~

Dette er en egenskap til fagkode som ikke lenger er i praktisk bruk, og vil trolig forsvinne ved neste versjon av Grep. Se heller "[[omfang-vitnemaal|property_omfang-vitnemaal]]" som vi bruker til å uttrykke det samme.

Det er kun 14 **utgåtte** fagkoder som har denne verdien i Grep i dag. Derfor lar vi disse ligge i fred :wink:

##### Egenskap for:
- fagkode

<a name="eksempel_json"></a>
##### Eksempel, json:
Eksempelet nedenfor er hentet fra fagkoden <a href="https://data.udir.no/kl06/v201906/fagkoder/IDR2104">IDR2104</a>.
```json
"omfang-til-naa": "56",
```
##### URI for "omfang-til-naaa" som attributt i json-ld/RDF/SPARQL
https://psi.udir.no/ontologi/kl06/omfang-til-naa

##### Datatype for verdier
String