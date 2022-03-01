> Denne siden er en del av [[Liste over properties/egenskaper i Grep|liste_properties]]

# "omfang-vitnemaal"

### Definisjon, "omfang-vitnemaal" | Definition, "extent-diploma"
-  @nob: "omfang-vitnemaal": _Egenskap for fagkode for å angi hvor mange timer (60 min.-enheter) som skal benyttes på dokumentasjon, og tilsvarer timer for ett år for ettårige fag, og akkumulert for flerårige fag_
- @eng: "extent-diploma": _Attribute for "fagkode" (subject code) to specify how many hours (units of 60 minutes) which is applied to the documentation, and corresponds to one-year hours for one-year subjects, and accumulated for multi-year subjects_

### Presisering av definisjonen for "omfang-vitnemaal"
Omfang-vitnemål er omfanget som benyttes på dokumentasjon (ikke bare vitnemål), og tilsvarer ett år for ettårige fag, og akkumulert for flerårige fag. 

Fag/opplæring som avsluttes/avbrytes/pauses før de er ferdige, skal fortsatt dokumenteres av ulike årsaker og da trengs timetallet til dokumentasjon. Vi har tidligere forsøkt et eget felt for dette ("<del>[[omfang-til-naa|property_omfang-til-naa]]</del>"), men her styres vi litt av hva de gamle systemene i sektor takler av felt, så det har endt med at vi har vært tvunget til å fortsette å benytte "omfang-vitnemaal" også for dette formålet.

##### Egenskap for:
- fagkode

<a name="eksempel_json"></a>
##### Eksempel, json:
Eksempelet nedenfor er hentet fra fagkoden <a href="https://data.udir.no/kl06/v201906/fagkoder/ADI2001">ADI2001</a>.
```json
"omfang-vitnemaal": "253",
```
##### URI for "omfang-vitnemaal"</del> som attributt i json-ld/RDF/SPARQL
https://psi.udir.no/ontologi/kl06/omfang-vitnemaal

##### Datatype for verdier
String