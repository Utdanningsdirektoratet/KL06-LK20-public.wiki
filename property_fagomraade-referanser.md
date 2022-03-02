> Denne siden er en del av [[Liste over properties/egenskaper i Grep|liste_properties]]

# "fagomraade-referanser"

### Definisjon, "fagomraade-referanser" | Definition, "subject-area-references"
-  @nob: "fagomraade-referanser": _Egenskap for "opplaeringsfag" for å angi faglige innholdskategorier til statistisk bruk_
- @eng: "subject-area-references": _Attribute for "opplaeringsfag" (teaching subjects) for specifying academic content categories for statistical purposes_

> Se også attributtet for grep-typen [[fagomraade|type_fagomraade]], "[[fagkategori|property_fagkategori]]"

<!-- 
-  @nob: "fagomraade-referanser": _Overordnet gruppering av opplæringsfag i faglige innholdskategorier for statistisk bruk"_
- @eng: "subject-category": _Parent grouping of "opplaeringsfag" (teaching subjects) in academic content categories for statistical purposes_
-->

##### Egenskap for:
- opplaeringsfag

#### Eksempel på fagområder som hierarkisk har en fagkategori over seg
- **FKAT500, Realfag**
   - FOMR501, Biologi
   - FOMR502, Fysikk
   - FOMR503, Geofag
   - FOMR504, Informasjonsteknologi
   - FOMR505, Kjemi
   - FOMR506, Matematikk
   - FOMR507, Naturfag
   - FOMR508, Teknologi og forskningslære

Se også json-eksempelet nedenfor.

<a name="eksempel_json"></a>
##### Eksempel, json:
Eksempelet nedenfor er hentet fra opplæringsfaget <a href="https://data.udir.no/kl06/v201906/opplaeringsfag/BIO1Z01">BIO1Z01</a>.
```json
"fagomraade-referanser": [
    {
        "kode": "FOMR501",
        "uri": "http://psi.udir.no/kl06/FOMR501",
        "url-data": "https://data.udir.no/kl06/v201906/fagomraader/FOMR501",
        "tittel": "Biologi",
        "gyldighet": {
            "gyldig-fra": null,
            "gyldig-til": null
        },
        "id": "uuid:d8a9348e-1734-4744-9952-a0082e14e1fe",
        "grep-type": "http://psi.udir.no/ontologi/kl06/fagomraade",
        "status": "https://data.udir.no/kl06/v201906/status/status_publisert"
    }
],
```

##### URI for "fagomraade-referanser" som attributt i json-ld/RDF/SPARQL
https://psi.udir.no/ontologi/kl06/fagomraade-referanser


##### Datatype for verdier
Array av objekter av grep-typen [[fagomraade|type_fagomraade]]