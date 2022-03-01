> Denne siden er en del av [[Liste over properties/egenskaper i Grep|liste_properties]]

# "dokumenttype"

### Definisjon, "dokumenttype" | Definition, "document-type"
-  @nob: "dokumenttype": _Egenskap for merknad for å angi om den gjelder for enten “Vitnemål” eller “Kompetansebevis”_
- @eng: "document-type": _Property for notice ("merknad") to specify whether it applies to either "diploma" or "certificate of competence/vocational training certificate"_

##### Egenskap for:
- merknad

<a name="eksempel_json"></a>
##### Eksempel, json:
Eksempelet nedenfor er hentet fra merknaden <a href="https://data.udir.no/kl06/v201906/merknader/FAM01">FAM01</a>.
```json
"dokumenttype": [
    {
        "beskrivelse": [
            {
                "spraak": "nob",
                "verdi": "Kompetansebevis"
            },
            {
                "spraak": "nno",
                "verdi": "Kompetansebevis"
            },
            {
                "spraak": "default",
                "verdi": "Kompetansebevis"
            }
        ],
        "uri": "http://psi.udir.no/kl06/dokumenttype_kompetansebevis","grep-type": "http://psi.udir.no/ontologi/kl06/dokumenttype"
    },
    {
        "beskrivelse": [
            {
                "spraak": "nob",
                "verdi": "Vitnemål"
            },
            {
                "spraak": "nno",
                "verdi": "Vitnemål"
            },
            {
                "spraak": "default",
                "verdi": "Vitnemål"
            }
        ],
        "uri": "http://psi.udir.no/kl06/dokumenttype_vitnemaal",
        "grep-type": "http://psi.udir.no/ontologi/kl06/dokumenttype"
    }
],
```
##### URI for "dokumenttype"</del> som attributt i json-ld/RDF/SPARQL
https://psi.udir.no/ontologi/kl06/dokumenttype


##### Datatype for verdier
Array av objekter


##### Liste over forekomster av "dokumenttype"
- Mulige dokumettyper i Grep (og merknader kan ha array av begge)
   - "Kompetansebevis",  som har uri'en http://psi.udir.no/kl06/dokumenttype_kompetansebevis
   - "Vitnemål", som har uri'en http://psi.udir.no/kl06/dokumenttype_vitnemaal
- <a href="https://sparql-beta-data.udir.no/sparql?name=&infer=true&sameAs=true&query=PREFIX%20u%3A%20%3Chttp%3A%2F%2Fpsi.udir.no%2Fontologi%2Fkl06%2F%3E%0APREFIX%20st%3A%20%3Chttps%3A%2F%2Fbeta-grep4-rest.azurewebsites.net%2Fkl06%2Fv201906%2Fstatus%2Fstatus_%3E%0Aselect%20*%20where%20%7B%20%0A%09%3Fs%20u%3Adokumenttype%20%3Fdokumenttype%20%3B%0A%20%20%20%20%20%20%20u%3Astatus%20st%3Apublisert%20%3B%20%23%20gir%20kun%20publiserte%0A%7D%0AORDER%20BY%20%3Fs">Denne sparql-spørringen gir en liste over merknader som har hvilke(n) dokumenttype(r)</a>.