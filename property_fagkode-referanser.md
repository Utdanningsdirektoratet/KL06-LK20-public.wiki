> Denne siden er en del av [[Liste over properties/egenskaper i Grep|liste_properties]]

# "fagkode-referanser"

### Definisjon, "fagkode-referanser" | Definition, "subject-code-references"
-  @nob: "fagkode-referanser": _Egenskap for "opplaeringsfag" for å angi fagkode(r) som gjelder for opplæringsfaget_
- @eng: "subject-code-references": _Attribute for "opplaeringsfag" (teaching subjects) to specify "fagkode"(subject-codes) that apply to the teaching subject_

##### Egenskap for:
- opplaeringsfag

<a name="eksempel_json"></a>
##### Eksempel, json:
Eksempelet nedenfor er hentet fra opplæringsfaget <a href="https://data.udir.no/kl06/v201906/opplaeringsfag/BIO1Z01">BIO1Z01</a>.
```json
"fagkode-referanser": [
    {
        "kode": "REA3001",
        "uri": "http://psi.udir.no/kl06/REA3001",
        "url-data": "https://data.udir.no/kl06/v201906/fagkoder/REA3001",
        "tittel": "Biologi 1",
        "gyldighet": {
            "gyldig-fra": null,
            "gyldig-til": "2021-07-31T00:00:00"
        },
        "id": "uuid:17f862d6-6121-4973-8fb7-635da09b2ed8",
        "grep-type": "http://psi.udir.no/ontologi/kl06/fagkode",
        "status": "https://data.udir.no/kl06/v201906/status/status_publisert"
    }
],
```

##### URI for "fagkode-referanser" som attributt i json-ld/RDF/SPARQL
https://psi.udir.no/ontologi/kl06/fagkode-referanser


##### Datatype for verdier
Array av objekter av grep-typen [[fagkode|type_fagkode]]