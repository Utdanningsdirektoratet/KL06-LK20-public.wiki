> Denne siden er en del av [[Liste over properties/egenskaper i Grep|liste_properties]]

# "omfang-vitnemaal"

### Definisjon, "omfang-vitnemaal" | Definition, "extent-diploma"
-  @nob: "omfang-vitnemaal": _antall timer (60 min.-enheter) som skal føres på vitnemålet for en fagkode_
- @eng: "extent-diploma": _number of hours (60-minute units) that are to be entered on the diploma for a subject code_


**Merknad:** Tilsvarer timer for ett år for ettårige fag, og akkumulert for flerårige fag.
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