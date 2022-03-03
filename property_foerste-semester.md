> Denne siden er en del av [[Liste over properties/egenskaper i Grep|liste_properties]]

# "foerste-semester"

### Definisjon, "foerste-semester" | Definition, "determination-text"
-  @nob: "foerste-semester": _Egenskap som brukes av flere grep-typer for å angi første mulige semester elementet gjelder for_
- @eng: "determination-text": _Property used by several grep-types to enter the first possible "semester" the element applies_


##### Egenskap for:
- utdanningsprogram
- programomraade

<a name="eksempel_json"></a>
##### Eksempel, json:
Eksempelet nedenfor er hentet fra læreplanen <a href="https://data.udir.no/kl06/v201906/laereplaner-lk20/MAT01-05">MAT01-05</a>.
```json
"foerste-semester": {
    "beskrivelse": [
        {
            "spraak": "nob",
            "verdi": "Høst 2006"
        },
        {
        "spraak": "default",
        "verdi": "Høst 2006"
        }
    ],
    "uri": "http://psi.udir.no/kl06/semester_hoest_2006",
    "grep-type": "http://psi.udir.no/ontologi/kl06/semester"
},
```

##### URI for "foerste-semester" som attributt i json-ld/RDF/SPARQL
https://psi.udir.no/ontologi/kl06/foerste-semester


##### Datatype for verdier
Array av objekter av typen [[semester|type_semester]]