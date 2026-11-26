> Denne siden er en del av [[Liste over properties/egenskaper i Grep|liste_properties]]

# "forklaring"

### Definisjon, "forklaring" | Definition, "explanation"
-  @nob: "forklaring": _pedagogisk tekst skrevet av læreplanforfatterne eller de som forvalter læreplanen, som ikke er en del av forskriftsteksten_
- @eng: "explanation": _educational text written by the curriculum authors or those who manage the curriculum, which is not part of the regulation text_


**Merknad:** Brukes av kjerneelement (LK20) og kompetansemål (LK20).
##### Egenskap for:
- kjerneelement_lk20
- kompetansemaal_lk20

(...i praksis, for Grep støtter forklaring for flere typer elementer. Vi oppdaterer denne lista etter hvert som flere anvendelser kommer ut)

<a name="eksempel_json"></a>
##### Eksempel, json:
Eksempelet nedenfor er hentet fra kompetansemåelt <a href="https://data.udir.no/kl06/v201906/kompetansemaal-lk20/KM1769">KM1769</a>.
```json
"forklaring": [
    {
        "spraak": "default",
        "verdi": "<p>Mattradisjonar og måltidsskikkar kan variere i den samiske befolkninga. Dette bør belysast i opplæringa.</p>"
    },
    {
        "spraak": "nno",
        "verdi": "<p>Mattradisjonar og måltidsskikkar kan variere i den samiske befolkninga. Dette bør belysast i opplæringa.</p>"
    },
    {
        "spraak": "nob",
        "verdi": "<p>Mattradisjoner og måltidsskikker kan variere i den samiske befolkningen. Dette bør belyses i opplæringen.</p>"
    }
],
```

##### URI for "forklaring" som attributt i json-ld/RDF/SPARQL
https://psi.udir.no/ontologi/kl06/forklaring


##### Datatype for verdier
Array av [[språkversjonerte tekstobjekter|Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst]]