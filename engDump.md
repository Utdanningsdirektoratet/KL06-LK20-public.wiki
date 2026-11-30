> For Norwegian, see [[Dump]]

# Dump of json and jsonld
The endpoints:
- "json-zip": "https://data.udir.no/kl06/v201906/dump/json" which returns the file v201906.json.zip
  - the zip file is organised in folders by type
- "jsonld-zip": "https://data.udir.no/kl06/v201906/dump/jsonld" which returns the file v201906.jsonld.zip
  - the zip file is not organised in folders. This is an advantage when importing into RDF databases (triple stores), e.g. Apache Jena Fuseki

The endpoints return the latest dump, tied to the nightly data load. From experience the load is finished around 00:30 every night, but if you fetch the file after about 01:00, you can be reasonably sure of getting the latest version.
<br><br><br>
> _We use jsonld.zip ourselves every night when we update our SPARQL endpoint ([see separate wiki](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/engHome)). The routine is that we delete the entire graph database and import the fresh zip file every night._
