Denne siden er en del av [[Videreutvikling]]
> <strong>Vår referanse:</strong> GREPF-1250<br>
> <strong>Status:</strong> Under arbeid (ikke satt i produksjon)<br>
> <strong>NB:</strong> Beskrivelsene nedenfor kan avvike fra den endelige løsningen

## Brukerhistorie
Som ekstern bruker ønsker jeg å kunne laste ned dump av hele Grep slik det tilbys gjennom API for å unngå traversering over nett når jeg uansett ønsker hele datasettet.

## Løsningsbeskrivelse
Det genereres allerede i dag dump av hele API som del av foringen av grafsøk-tjenesten. En snurre leser hele API som json til dumpfil, deretter konverteres denne til jsonld-dumpfil, som så fores inn til [GraphDB](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/).

Vi skal nå tilgjengeliggjøre disse to dumpfilene eksternt, og vi går for to endepunkter, en for json og en for jsonld. I og med at filene er pakket sammen i zip-format er det ikke aktuelt å benytte kun fil-suffix, slik som for andre endepunkt (eks: .json .jsonld).

Endepunktene kan være slik (justeres etter at utvikler har fått jobbet med saken om nødvendig):
- "jsonld-zip": "https://data.udir.no/kl06/v201906/dump/201906-jsonld.zip",
- "json-zip": "https://data.udir.no/kl06/v201906/dump/201906-json.zip"

Dette vil da være siste dump, koblet mot nattlig tanking.

Alternativt, for å få med timestamp:<br>
https://data.udir.no/kl06/v201906/dump som gir lenker til filene med timestamp i filnavn.<br>
Dette er sannsynligvis noe vi kan se på senere.