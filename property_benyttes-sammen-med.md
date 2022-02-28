> Denne siden er en del av [[Liste over properties/egenskaper i Grep|liste_properties]]

# "benyttes-sammen-med"

## Definisjon, "benyttes-sammen-med" | Definition, "used-together-with"
-  @nob: "benyttes-sammen-med": _Egenskap for fagkode for å angi andre fagkoder denne som hører sammener som hører sammen (der det finnes finnes flere innenfor samme opplæringsfag)_
- @eng: "used-together-with": _Attribute for "fagkode" (subject code) that shows which other subject codes that are part of the overall assessment of the same subject (where there are several within the same "opplaeringsfag" (teaching subject))_

<a name="eksempel_json"></a>
##### Eksempel, json:
Eksempelet nedenfor er hentet fra fagkoden <a href="https://data.udir.no/kl06/v201906/fagkoder/ADI2003">ADI2003</a>.
```json
"benyttes-sammen-med": [
    {
        "kode": "ADI2001",
        "uri": "http://psi.udir.no/kl06/ADI2001",
        "url-data": "https://data.udir.no/kl06/v201906/fagkoder/ADI2001",
        "tittel": "Nyanlegg",
        "gyldighet": {
            "gyldig-fra": null,
            "gyldig-til": null
            },
        "id": "uuid:22f38a2a-e0eb-4d3e-bb0d-c16a997e9c64",
        "grep-type": "http://psi.udir.no/ontologi/kl06/fagkode",
        "status": "https://data.udir.no/kl06/v201906/status/status_publisert"
    },
    {
        "kode": "ADI2002",
        "uri": "http://psi.udir.no/kl06/ADI2002",
        "url-data": "https://data.udir.no/kl06/v201906/fagkoder/ADI2002",
        "tittel": "Drift og vedlikehold",
        "gyldighet": {
            "gyldig-fra": null,
            "gyldig-til": null
        },
        "id": "uuid:2feef118-dd7a-4cd0-91bc-cd1ea6bdb50f",
        "grep-type": "http://psi.udir.no/ontologi/kl06/fagkode",
        "status": "https://data.udir.no/kl06/v201906/status/status_publisert"
    }
],
```
##### URI for aarstrinn som attributt i json-ld/RDF/SPARQL
https://psi.udir.no/ontologi/kl06/benyttes-sammen-med

##### Datatype for verdier
Array av objekter