> Denne siden er en del av [[Liste over properties/egenskaper i Grep|liste_properties]]

# "status"

## Definisjon, "status" | Definition, "status"
-  @nob: "status": _angivelse av om et element er publisert (del av gjeldende tilbud) eller utgått (ikke lenger tilbudt)_
- @eng: "status": _indication of whether an element is published (part of the current offer) or expired (no longer offered)_

Bruk "status" (ikke "gyldig-fra"/"gyldig-til") til å avgjøre om et element er gjeldende. Se [[gyldighet|property_gyldighet]].

##### Eksempel, json:
```json
"status": "https://data.udir.no/kl06/v201906/status/status_publisert",
```
Verdien er en lenke til en forekomst av typen [[status|type_status]].

##### Verdier som brukes i dag
- `status_publisert`: gjeldende/gyldig
- `status_utgaatt`: utgått (elementet står igjen i Grep, for eksempel fordi det er brukt i eldre dokumentasjon)

Typen [[status|type_status]] har også forekomstene `status_under_arbeid`, `status_til_revidering` og `status_ugyldig`, men disse forekommer ikke i de åpne dataene.

##### URI for status i json-ld/RDF/SPARQL
https://psi.udir.no/ontologi/kl06/status

##### Datatype for verdier
URI (lenke til en forekomst av [[status|type_status]])

##### Merk
- Ikke alle typer har "status". For eksempel har [[hovedomraade|type_hovedomraade]] ikke status; den følger tilhørende læreplan.
