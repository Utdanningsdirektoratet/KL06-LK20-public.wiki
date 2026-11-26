> Denne siden er en del av [[Liste over properties/egenskaper i Grep|liste_properties]]

# "siste-semester"

### Definisjon, "siste-semester" | Definition, "determination-text"
-  @nob: "siste-semester": _siste mulige semester et element gjelder for_
- @eng: "determination-text": _last possible semester that an element applies to_



**Merknad:** Brukes av flere typer.
##### Egenskap for:
- utdanningsprogram
- programomraade

<a name="eksempel_json"></a>
##### Eksempel, json:
Eksempelet nedenfor er hentet fra utdanningsprogrammet <a href="https://data.udir.no/kl06/v201906/utdanningsprogram/SS">SS</a>.
```json
"siste-semester": {
    "beskrivelse": [
        {
            "spraak": "nob",
            "verdi": "Vår 2023"
        },
        {
        "spraak": "default",
        "verdi": "Vår 2023"
        }
    ],
    "uri": "http://psi.udir.no/kl06/semester_vaar_2023",
    "grep-type": "http://psi.udir.no/ontologi/kl06/semester"
},
```

##### URI for "siste-semester" som attributt i json-ld/RDF/SPARQL
https://psi.udir.no/ontologi/kl06/siste-semester


##### Datatype for verdier
Array av objekter av typen [[semester|type_semester]]