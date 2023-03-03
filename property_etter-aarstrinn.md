> Denne siden er en del av [[Liste over properties/egenskaper i Grep|liste_properties]]

# "etter-aarstrinn"

### Definisjon, "etter-aarstrinn" | Definition, "achieved-after-year-level"
-  @nob: "etter-aarstrinn": _Egenskap for "kompetansemaalsett" for å angi etter hvilket årstrinn kompetansen skal være oppnådd_
- @eng: "has-achieved-after-year-level": _Property for "kompetansemaalsett" (competence aim set), indicating by what year the learner will have aquired the competences described by the set_

##### Egenskap for:
- kompetansemaalsett
- kompetansemaalsett_lk20
> I json-ld/RDF/SPARQL mangler "etter-aarstrinn" for kompetansemaalsett_lk20; gå da via "etter-fag", som fører til tilhørende "opplaeringsfag", og denne sin "for-aarstrinn". Vi har opprettet sak for å rette dette.

<a name="eksempel_json"></a>
##### Eksempel, json:
Eksempelet nedenfor er hentet fra kompetansemålsettet <a href="https://data.udir.no/kl06/v201906/kompetansemaalsett-lk20/KV370">KV370</a>.
```json
"etter-aarstrinn": [
    {
        "kode": "vg2",
        "uri": "http://psi.udir.no/kl06/vg2",
        "url-data": "https://data.udir.no/kl06/v201906/aarstrinn/vg2",
        "tittel": "Videregående trinn 2",
        "gyldighet": {
            "gyldig-fra": null,
            "gyldig-til": null
        },
        "id": "http://psi.udir.no/laereplan/aarstrinn/vg2",
        "grep-type": "http://psi.udir.no/ontologi/kl06/aarstrinn",
        "status": "https://data.udir.no/kl06/v201906/status/status_publisert"
    }
],
```

##### URI for "etter-aarstrinn"</del> som attributt i json-ld/RDF/SPARQL
https://psi.udir.no/ontologi/kl06/etter-aarstrinn


##### Datatype for verdier
Array av objekter av grep-typen [[aarstrinn|type_aarstrinn]]

<!--
### Verdt å merke seg om "etter-aarstrinn"
-->