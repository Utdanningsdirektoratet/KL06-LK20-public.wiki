> Denne siden er en del av [[Liste over properties/egenskaper i Grep|liste_properties]]

# "fagtype"

### Definisjon, "fagtype" | Definition, "subject-type"
-  @nob: "fagtype": _fagtype en fagkode, et opplæringsfag eller en læreplan tilhører_
- @eng: "subject-type": _subject type that a subject code, teaching subject or curriculum belongs to_


**Merknad:** Fagtype er en gruppering av fag etter Rundskriv Udir-1 for et gitt år. Brukes både på læreplaner i LK06 og LK20.
> Se også definisjonen av grep-typen [[fagtype|type_fagtype]] som gir et mer presist svar på selve konseptet "fagtype".

##### Egenskap for:
- fagkode
- laereplan
- laereplan_lk20
- opplaeringsfag

<a name="eksempel_json"></a>
##### Eksempel, json:
Eksempelet nedenfor er hentet fra opplæringsfaget <a href="https://data.udir.no/kl06/v201906/opplaeringsfag/BIO1Z01">BIO1Z01</a>.
```json
"fagtype": {
    "kode": "fagtype_valgfritt_programfag",
    "uri": "http://psi.udir.no/kl06/fagtype_valgfritt_programfag",
    "url-data": "https://data.udir.no/kl06/v201906/fagtyper/fagtype_valgfritt_programfag",
    "tittel": "Valgfritt programfag",
    "gyldighet": {
        "gyldig-fra": null,
        "gyldig-til": null
    },
    "id": "http://psi.udir.no/ontologi/valgfritt_programfag",
    "grep-type": "http://psi.udir.no/ontologi/kl06/fagtype",
    "status": "https://data.udir.no/kl06/v201906/status/status_publisert"
},
```

##### URI for "fagtype" som attributt i json-ld/RDF/SPARQL
https://psi.udir.no/ontologi/kl06/fagtype


##### Datatype for verdier
Referanse til objekt av grep-typen [[fagtype|type_fagtype]]