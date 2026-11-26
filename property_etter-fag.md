> Denne siden er en del av [[Liste over properties/egenskaper i Grep|liste_properties]]

# "etter-fag"

### Definisjon, "etter-fag" | Definition, "after-subject"
-  @nob: "etter-fag": _opplæringsfag som samleuttrykk for den samlede kompetansen et kompetansemålsett angir_
- @eng: "after-subject": _teaching subject as a collective expression of the total competence that a set of competence aims specifies_


**Merknad:** Knyttet til det refererte opplæringsfagets fagkode-referanser.
##### Egenskap for:
- kompetansemaalsett
- kompetansemaalsett_lk20

<a name="eksempel_json"></a>
##### Eksempel, json:
Eksempelet nedenfor er hentet fra kompetansemålsettet <a href="https://data.udir.no/kl06/v201906/kompetansemaalsett-lk20/KV370">KV370</a>.
```json
"etter-fag": [
    {
        "kode": "AKT2Z05",
        "uri": "http://psi.udir.no/kl06/AKT2Z05",
        "url-data": "https://data.udir.no/kl06/v201906/opplaeringsfag/AKT2Z05",
        "tittel": "Administrasjon",
        "gyldighet": {
            "gyldig-fra": "2021-08-01T00:00:00",
            "gyldig-til": null
        },
        "id": "uuid:c29fd178-2c53-4010-9fe4-77f7374ff65f",
        "grep-type": "http://psi.udir.no/ontologi/kl06/opplaeringsfag",
        "status": "https://data.udir.no/kl06/v201906/status/status_publisert"
    }
],
```

##### URI for "etter-fag" som attributt i json-ld/RDF/SPARQL
https://psi.udir.no/ontologi/kl06/etter-fag


##### Datatype for verdier
Array av objekter av grep-typen [[opplaeringsfag|type_opplaeringsfag]]

<!--
### Verdt å merke seg om "etter-fag"
-->