> For English, see [[Dump of json and jsonld|engDump]]

# Dump av json og jsonld
Endepunktene:
- "json-zip": "https://data.udir.no/kl06/v201906/dump/json" som returnerer fila v201906.json.zip
  - zip-fila er ordnet etter mapper pr. type
- "jsonld-zip": "https://data.udir.no/kl06/v201906/dump/jsonld" som returnerer fila v201906.jsonld.zip
  - zip-fila  er ikke ordnet etter mapper. Det er en fordel ved import til RDF-databaser (triple stores) som f.eks. Apache Jena Fuseki

Endepunktene returnerer siste dump, koblet mot nattlig tanking. Tankingen er av erfaring ferdig rundt 00:30 hver natt, men hvis du henter fila etter ca 01:00, er du rimelig sikker på å få siste versjon.
<br><br><br>
> _Vi kan nevne at vi selv bruker jsonld.zip hver natt når vi oppdaterer SPARQL-endepunktet vårt ([se egen wiki](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/)). Rutinen er at vi sletter hele graf-databasen, og importerer den ferske zip-fila hver natt._