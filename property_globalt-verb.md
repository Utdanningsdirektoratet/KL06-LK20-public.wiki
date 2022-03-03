> Denne siden er en del av [[Liste over properties/egenskaper i Grep|liste_properties]]

# "globalt-verb"

### Definisjon, "globalt-verb-kapittel" | Definition, "global-verb"
-  @nob: "globalt-verb": _Egenskap for kompetansemaal_lk20 for å angi om verbet gjelder for alle kompetansemål i LK20 (hvis ikke, gjelder det kun for tilhørende læreplan)_
- @eng: "global-verb": _Property for competence aims in lk20 to indicate whether the verb applies to all competence goals in LK20 (if not, it only applies to the associated curriculum)_

##### NB:
Hvis "true", er det ingen kobling til læreplaner (verbet kan brukes av alle). Hvis "false", har du en kobling, og da til kun én læreplan.

##### Egenskap for:
- verb_lk20

<a name="eksempel_json"></a>
##### Eksempel, json:
Eksempelet nedenfor er hentet fra opplæringsfaget <a href="https://data.udir.no/kl06/v201906/opplaeringsfag/ARB1Z04">ARB1Z04</a>.
```json
"globalt-verb": true,
```

##### URI for "globalt-verb" som attributt i json-ld/RDF/SPARQL
https://psi.udir.no/ontologi/kl06/globalt-verb

##### Datatype for verdier
Boolean