> Denne siden er en del av [[Liste over properties/egenskaper i Grep|liste_properties]]

# "for-aarstrinn"

### Definisjon, "for-aarstrinn" | Definition, "for-year-level"
-  @nob: "for-aarstrinn": _Egenskap for opplæringsfag for å angi hvilket årstrinn det gjelder for_
- @eng: "for-year-level": _Property for "opplæringsfag" (teaching subject) to specify which teaching level it applies_

##### Se også
[[etter-aarstrinn|property_etter-aarstrinn]] (som er en egenskap for [[kometansemaalsett|type_kompetansemaalsett]] og [[kometansemaalsett_lk20|type_kompetansemaalsett_lk20]])

##### Egenskap for:
- opplaeringsfag

<a name="eksempel_json"></a>
##### Eksempel, json:
Eksempelet nedenfor er hentet fra utdanningsprogrammet <a href="https://data.udir.no/kl06/v201906/opplaeringsfag/BIO1Z01">BIO1Z01</a>.
```json
"for-aarstrinn": [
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
    },
    {
        "kode": "vg3",
        "uri": "http://psi.udir.no/kl06/vg3",
        "url-data": "https://data.udir.no/kl06/v201906/aarstrinn/vg3",
        "tittel": "Videregående trinn 3",
        "gyldighet": {
            "gyldig-fra": null,
            "gyldig-til": null
        },
        "id": "http://psi.udir.no/laereplan/aarstrinn/vg3",
        "grep-type": "http://psi.udir.no/ontologi/kl06/aarstrinn",
        "status": "https://data.udir.no/kl06/v201906/status/status_publisert"
    }
],
```

##### URI for "for-aarstrinn" som attributt i json-ld/RDF/SPARQL
https://psi.udir.no/ontologi/kl06/for-aarstrinn


##### Datatype for verdier
Array av objekter av typen [[aarstrinn|type_aarstrinn]]

.
<!---
##### Litt research: (kjør i beta)
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX st: <https://beta-grep4-rest.azurewebsites.net/kl06/v201906/status/status_>
PREFIX d: <http://psi.udir.no/kl06/>
select distinct ?s ?ofTittel (COUNT(DISTINCT ?o ) AS ?ant)  where { 
 ?s a u:opplaeringsfag ;
    u:status st:publisert ;
    u:tittel ?ofTittel ;
    u:for-aarstrinn ?o  .
    FILTER (lang(?ofTittel) = "default")
#    MINUS {?s u:for-aarstrinn []}
}
GROUP BY ?s ?ofTittel
ORDER BY DESC(?ant) ?s
# Tot oppl.fag: 2157; publiserte: 1667
# av 1667 publ., antall for-aarstrinn 1666
# 308 oppl.fag har flere enn ett "for-aarstrinn"
```


-->