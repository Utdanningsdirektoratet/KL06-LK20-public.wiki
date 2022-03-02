> Denne siden er en del av [[Liste over properties/egenskaper i Grep|liste_properties]]

# "etter-fag"

### Definisjon, "etter-fag" | Definition, "after-subject"
-  @nob: "etter-fag": _Egenskap for kompetansemaalsett for å angi opplæringsfag som et samleuttrykk for den totale kompetansen som skal være oppnåd knyttet til det refererte opplæringsfagets fagkode-referanser_
- @eng: "after-subject": _Property for "kompetansemaalsett"/"kompetansemaalsett_lk20" (competence-aim-set) to specifying teaching-subject as a collective expression for the total competence that must be achieved in connection with the subject training subject's "fagkode" (subject-code) references_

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