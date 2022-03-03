> Denne siden er en del av [[Liste over properties/egenskaper i Grep|liste_properties]]

Pedagogisk tekst som ikke er en del av forskrifsteksten, men skrevet av læreplanforfatterne eller de som forvalter læreplanen

# "fortsetter-opplaering-i-samme-kompetansemaalsett-som"

### Definisjon, "fortsetter-opplaering-i-samme-kompetansemaalsett-som-kapittel" | Definition, "continuing-training-in-same-competence-aim-set-as"
-  @nob: "fortsetter-opplaering-i-samme-kompetansemaalsett-som": _Egenskap for opplæringsfag for å angi forrige opplæringsfag innenfor samme kompetansemålsett_
- @eng: "continuing-training-in-same-competence-aim-set-as": _Property for "opplaeringsfag" (teaching subject) to enter the previous "opplaeringsfag" within the same "kompetansemaalsett" (competence aim set)_

##### Egenskap for:
- opplaeringsfag

<a name="eksempel_json"></a>
##### Eksempel, json:
Eksempelet nedenfor er hentet fra opplæringsfaget <a href="https://data.udir.no/kl06/v201906/opplaeringsfag/ARB1Z04">ARB1Z04</a>.
```json
"fortsetter-opplaering-i-samme-kompetansemaalsett-som": [
    {
        "kode": "ARB1Z03",
        "uri": "http://psi.udir.no/kl06/ARB1Z03",
        "url-data": "https://data.udir.no/kl06/v201906/opplaeringsfag/ARB1Z03",
        "tittel": "Arbeidslivsfag, 8. årstrinn",
        "gyldighet": {
            "gyldig-fra": null,
            "gyldig-til": null
        },
        "id": "uuid:ebc84fa3-9cdd-49c1-9b5c-ae6999b361e0",
        "grep-type": "http://psi.udir.no/ontologi/kl06/opplaeringsfag",
        "status": "https://data.udir.no/kl06/v201906/status/status_publisert"
    }
],
```

##### URI for "fortsetter-opplaering-i-samme-kompetansemaalsett-som" som attributt i json-ld/RDF/SPARQL
https://psi.udir.no/ontologi/kl06/fortsetter-opplaering-i-samme-kompetansemaalsett-som

##### Datatype for verdier
Array av objekter av grep-typen [[opplaeringsfag|type_opplaeringsfag]]

..
<!-- 
```sparql
# Det korteste eksempelet:
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
select distinct *  where {
    ?s u:fortsetter-opplaering-i-samme-kompetansemaalsett-som ?fortsetter-opplaering-i-samme-kompetansemaalsett-som .
    bind(strlen(?fortsetter-opplaering-i-samme-kompetansemaalsett-som) as ?AntTegn)
} ORDER BY ?AntTegn
```
-->