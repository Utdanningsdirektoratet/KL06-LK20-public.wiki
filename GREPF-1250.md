Denne siden er en del av [[Videreutvikling]]
> For English, see [the English version below](#english)<br>
> <strong>Vår referanse:</strong> GREPF-1250<br>
> <strong>Status:</strong> (Prodsatt 2021-10-06)

# Dump av json og json-ld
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

<br>

---
<a name="english"></a>
> **English version.** This page is part of [[Further development|engVidereutvikling]]<br>

> <strong>Our reference:</strong> GREPF-1250<br>
> <strong>Status:</strong> (Put into production 2021-10-06)

# Dump of json and json-ld
## User story
As an external user, I want to be able to download a dump of all of Grep as offered through the API, to avoid traversing over the network when I want the whole dataset anyway.

## Solution description
A dump of the whole API is already generated today as part of feeding the graph search service. A job reads the whole API as json into a dump file, which is then converted into a jsonld dump file, which is then fed into [GraphDB](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/).

We will now make these two dump files available externally, and we go for two endpoints, one for json and one for jsonld.

The endpoints:
- "json-zip": "https://data.udir.no/kl06/v201906/dump/json", which returns the file v201906.json.zip
  - the zip file is organised in folders by type
- "jsonld-zip": "https://data.udir.no/kl06/v201906/dump/jsonld", which returns the file v201906.jsonld.zip
  - the zip file is not organised in folders. This is an advantage when importing into RDF databases (triple stores) such as GraphDB

The endpoints return the latest dump, tied to the nightly load. In our experience the load is finished around 00:30 every night, but if you fetch the file after about 01:00, you can be fairly sure of getting the latest version.
