> Denne siden er en del av [[Liste over properties/egenskaper i Grep|liste_properties]]

# "fagkategori"

### Definisjon, "fagkategori" | Definition, "subject-category"
<!-- -  @nob: "fagkategori": _Overordnet gruppering av opplæringsfag i faglige innholdskategorier for statistisk bruk"_
- @eng: "subject-category": _academic content category that is hierarchically superordinate to a subject area_

**Merknad:** Brukes til statistikk.
-->
-  @nob: "fagkategori": _faglig innholdskategori som er hierarkisk overordnet et fagområde_
- @eng: "subject-category": _Attribute for "fagomraade" (subject area) to specify a hierarchically parent academic content category (for statistical purposes)_

##### Egenskap for:
- fagomraade

##### Eksempel på fagkategori som hierarkisk har fagområder under seg
- **FKAT500, Realfag**
   - FOMR501, Biologi
   - FOMR502, Fysikk
   - FOMR503, Geofag
   - FOMR504, Informasjonsteknologi
   - FOMR505, Kjemi
   - FOMR506, Matematikk
   - FOMR507, Naturfag
   - FOMR508, Teknologi og forskningslære

Altså – fagområdet FOMR501, Biologi har egenskapen "fagkategori" som peker på fagkategorien FKAT500, Realfag. Se også json-eksempelet nedenfor.


<a name="eksempel_json"></a>
##### Eksempel, json:
Eksempelet nedenfor er hentet fra fagområdet <a href="https://data.udir.no/kl06/v201906/fagomraader/FOMR501">FOMR501</a>.
```json
"uri": "http://psi.udir.no/kl06/FOMR501",
"url-data": "https://data.udir.no/kl06/v201906/fagomraader/FOMR501",
"tittel": [
    {
        "spraak": "nno",
        "verdi": "Biologi"
    },
,,,
"fagkategori": [
    {
        "kode": "FKAT500",
        "uri": "http://psi.udir.no/kl06/FKAT500",
        "url-data": "https://data.udir.no/kl06/v201906/fagkategorier/FKAT500",
        "tittel": "Realfag",
        "gyldighet": {
            "gyldig-fra": null,
            "gyldig-til": null
        },
        "id": "uuid:eaf38211-76ee-421a-8655-f4ddd103bf8d",
        "grep-type": "http://psi.udir.no/ontologi/kl06/fagkategori",
        "status": "https://data.udir.no/kl06/v201906/status/status_publisert"
    }
]
```

##### URI for "fagkategori" som attributt i json-ld/RDF/SPARQL
https://psi.udir.no/ontologi/kl06/fagkategori


##### Datatype for verdier
Array av objekter

<!--
### SPARQL-spørring for å liste ut fagkategorier og underliggende fagområder:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
select ?fKat ?fKatTittel ?fOmr ?fOmrTittel  where { 
	?fOmr u:fagkategori ?fKat ;
          u:tittel ?fOmrTittel .
    ?fKat u:tittel ?fKatTittel .
    FILTER (lang(?fOmrTittel) = "default")
    FILTER (lang(?fKatTittel) = "default")
#bind(strlen(?tittel) as ?antTegn)
}
ORDER BY ?fKat ?fOmr
```
-->