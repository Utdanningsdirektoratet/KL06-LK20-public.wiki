> Denne siden er en del av [[Liste over properties/egenskaper i Grep|liste_properties]]<br>
> Denne egenskapen er ferdigutviklet, men ikke publisert ennå. Se [[GREPF-1649]] for status.

# "gjenbruk-av"

### Definisjon, "gjenbruk-av" | Definition, "reuse-of"
-  @nob: "globalt-verb": _Egenskap for kompetansemaal_lk20 for å angi hvilket kompetansemål (LK20) fra forrige læreplanrevisjon dette er gjenbruk av_
- @eng: "global-verb": _Property for competence aims in lk20 to indicate which competence aim (LK20) from the previous curriculum revision this is reuse of_


##### Egenskap for:
- kompetansemaal_lk20

<a name="eksempel_json"></a>
##### Eksempel, json:
Eksempelet nedenfor er hentet fra kompetansemålet <a href="https://data.udir.no/kl06/v201906/kompetansemaal-lk20/KM10382</a>.
```json
  "gjenbruk-av": {
    "kode": "KM1829",
    "uri": "http://psi.udir.no/kl06/KM1829",
    "url-data": "https://data.udir.no/kl06/v201906/kompetansemaal-lk20/KM1829",
    "tittel": "lytte til og forstå enkel og tydelig tale om personlige og dagligdagse emner",
    "gyldighet": {
      "gyldig-fra": null,
      "gyldig-til": null
    },
```
### JSON-LD og SPARQL (RDF):
I RDF vil denne referansen kun bestå av én enkel referanse
```json
  "gjenbruk-av": {
    "uri": "http://psi.udir.no/kl06/KM1829"
    },
```

##### URI for "gjenbruk-avb" som attributt i json-ld/RDF/SPARQL
https://psi.udir.no/ontologi/kl06/gjenbruk-av

##### Datatype for verdier
Array av referanseojekter