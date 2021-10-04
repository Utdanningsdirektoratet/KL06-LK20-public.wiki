Denne siden er en del av [[Videreutvikling]]
> <strong>Vår referanse:</strong> GREPF-1250<br>
> <strong>Status:</strong> (Prodsettes 2021-10-06 mellom 07:30 og 08:00, men filer kan først lastes ned etter påfølgende natt)

## Brukerhistorie
Som ekstern bruker ønsker jeg å kunne laste ned dump av hele Grep slik det tilbys gjennom API for å unngå traversering over nett når jeg uansett ønsker hele datasettet.

## Løsningsbeskrivelse
Det genereres allerede i dag dump av hele API som del av foringen av grafsøk-tjenesten. En snurre leser hele API som json til dumpfil, deretter konverteres denne til jsonld-dumpfil, som så fores inn til [GraphDB](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/).

Vi skal nå tilgjengeliggjøre disse to dumpfilene eksternt, og vi går for to endepunkter, ett for json og ett for jsonld.

Endepunktene:
- "json-zip": "https://data.udir.no/kl06/v201906/dump/json" som returnerer fila v201906.json.zip
  - zip-fila er ordnet etter mapper pr. type
- "jsonld-zip": "https://data.udir.no/kl06/v201906/dump/jsonld" som returnerer fila v201906.jsonld.zip
  - zip-fila  er ikke ordnet etter mapper. Det er en fordel ved import til RDF-databaser (tripple stores) som f.eks. GraphDB

Endepunktene returnerer siste dump, koblet mot nattlig tanking. Tankingen er av erfaring ferdig rundt 00:30 hver natt, men hvis du henter fila etter ca 01:00, er du rimelig sikker på å få siste versjon.
