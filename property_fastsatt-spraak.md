> Denne siden er en del av [[Liste over properties/egenskaper i Grep|liste_properties]]

# "fastsatt-spraak"

### Definisjon, "fastsatt-spraak" | Definition, "determination-language"
-  @nob: "fastsatt-spraak": _Egenskap for "laereplan" og "laereplan_lk20" for å angi hvilket språk/målform læreplanen er fastsatt på_
- @eng: "determination-date": _Attribute for "laereplan" and "laereplan_lk20" (curriculum) to specify the original language / language form for the curriculum_


##### Egenskap for:
- laereplan
- laereplan_lk20

<a name="eksempel_json"></a>
##### Eksempel, json:
Eksempelet nedenfor er hentet fra læreplanen <a href="https://data.udir.no/kl06/v201906/laereplaner-lk20/MAT01-05">MAT01-05</a>.
```json
"fastsettelsesinformasjon": {
    "fastsatt-spraak": {
            "kode": "nno",
            "uri": "http://psi.udir.no/kl06/nno",
            "url-data": "https://data.udir.no/kl06/v201906/spraak/nno",
            "tittel": "Nynorsk",
            "gyldighet": {
                "gyldig-fra": null,
                "gyldig-til": null
            },
```

##### URI for "fastsatt-spraak" som attributt i json-ld/RDF/SPARQL
https://psi.udir.no/ontologi/kl06/fastsatt-spraak


##### Datatype for verdier
Referanse til objekt av grep-typen [[spraak|type_spraak]]