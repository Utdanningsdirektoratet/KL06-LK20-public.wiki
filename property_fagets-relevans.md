> Denne siden er en del av [[Liste over properties/egenskaper i Grep|liste_properties]]

# "fagets-relevans"

### Definisjon, "fagets-relevans" | Definition, "the-subject's relevance"
-  @nob: "fagets-relevans": _Fritekstfelt for objektet "fagets-relevans-og-verdier" i (LK20) læreplanens "om-faget-kapittel"_
- @eng: "the-subject's relevance": _Free text field for the object "subject-relevance-and-values" in the (LK20) curriculum's  "about-the-subject-chapter"_

##### Egenskap for:
- laereplan_lk20

<a name="eksempel_json"></a>
##### Eksempel, json:
Eksempelet nedenfor er hentet fra læreplanen <a href="https://data.udir.no/kl06/v201906/laereplan-lk20/IDR06-03">IDR06-03</a>.
```json
"om-faget-kapittel": {
    "overskrift": {...}, 
    "forskrift": true},
    "fagets-relevans-og-verdier": {
        "overskrift": {...},
        "fagets-relevans": {
            "beskrivelse": {
                "tekst": [
                    {
                        "spraak": "default",
                        "verdi": "<p>Breddeidrett handler om et utvalg av aktiviteter og helsefremmende trening med allsidighet i fokus. Breddeidrett handler videre om at elevene får erfaring med allsidig aktivitet der de kan tilegne seg kunnskap og ferdigheter i trening og flere forskjellige aktiviteter.</p>"
                    },
                    {
                        "spraak": "nob",
                        "verdi": "<p>Breddeidrett handler om et utvalg av aktiviteter og helsefremmende trening med allsidighet i fokus. Breddeidrett handler videre om at elevene får erfaring med allsidig aktivitet der de kan tilegne seg kunnskap og ferdigheter i trening og flere forskjellige aktiviteter.</p>"
                    }
                ],
                "forskrift": true
            },
            "forklaring": []
        },
```

##### URI for "fagets-relevans" som attributt i json-ld/RDF/SPARQL
https://psi.udir.no/ontologi/kl06/fagets-relevans


##### Datatype for verdier
Array av objekter

<!--
### SPARQL-spørring for å finne de to korteste fagets-relevans-avsnitt:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
select * where { 
	?s u:fagets-relevans ?tittel ;
    u:grep-type ?type
    FILTER (lang(?tittel) = "default")
bind(strlen(?tittel) as ?antTegn)
}
ORDER BY ?antTegn
LIMIT 2
```
-->