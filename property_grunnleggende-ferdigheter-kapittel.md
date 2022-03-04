> Denne siden er en del av [[Liste over properties/egenskaper i Grep|liste_properties]]

# "grunnleggende-ferdigheter-kapittel"

### Definisjon, "grunnleggende-ferdigheter-kapittel" | Definition, "basic-skills-chapter"
-  @nob: "grunnleggende-ferdigheter-kapittel": _Egenskap for "laereplan" for å holde på kapittelet i læreplanen som beskriver de grunnleggende ferdighetene i faget_
- @eng: "basic-skills-chapter": _Property for "curriculum" to hold the chapter in the curriculum that describes the basic skills of the subject_

#### Ulikt løst for json og json-ld/rdf/sparql
I json er dette serialisert som objekter med underliggende objekter slik:
- **"grunnleggende-ferdigheter-kapittel":** Objekt
    - **"overskrift"**: Array av språkversjonerte tekstobjet med selve overskriften
    - **"innledning":** Array av språkversjonerte tekstobjekter med selve innledningen
    - **"<nocode>[</nocode>navnet på gitt grunnleggende ferdighet<nocode>]</nocode>":** Objekt
        - **"overskrift":** Array av språkversjonerte tekstobjekter med selve overskriften
        - **"tekst":** Array av språkversjonerte tekstobjekter med beskrivelse av den gitte grunnleggende ferdigheten i kontaks av denne læreplanen
    - **"<nocode>[</nocode>navnet på enda en grunnleggende ferdighet<nocode>]":**
        - osv...
    - **"fritekst":** Array av språkversjonerte tekstobjekter med alle  de grunnleggende ferdighetene i de tilfeller der to er slått sammen (f.eks _"Å kunne lese og skrive i..."_)

I json-ld/rdf/sparql er dette <a href="https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Forflatning-av-objekter-og-oppl%C3%B8fting-av-attributter,-JSON-VS-JSON-LD">forflatet</a> slik:
- **"grunnleggende-ferdigheter-innledning":** Språkversjonert string
- **"grunnleggende-ferdigheter-muntlig":** Språkversjonert string
- **"grunnleggende-ferdigheter-skrive":** Språkversjonert string
- **"grunnleggende-ferdigheter-lese":** Språkversjonert string
- **"grunnleggende-ferdigheter-regne":** Språkversjonert string
- **"grunnleggende-ferdigheter-digitale":** Språkversjonert string
- **"grunnleggende-ferdigheter-fritekst":** Språkversjonert string

> <strong>NB:</strong><br>Grep-typen "laereplan" har ikke referanser til grep-typen "grunnleggende_ferdighet_lk20", siden de kun er tekstobjekter i "laereplan". Det kan likevel være nyttig å lese definisjonen av typen [[grunnleggende_ferdighet_lk20|type_grunnleggende_ferdighet_lk20]].

##### Egenskap for:
- laereplan



##### URI'er for attributtene under "grunnleggende-ferdigheter-kapittel" i json-ld/RDF/SPARQL
- https://psi.udir.no/ontologi/kl06/grunnleggende-ferdigheter-innledning
- https://psi.udir.no/ontologi/kl06/grunnleggende-ferdigheter-muntlig
- https://psi.udir.no/ontologi/kl06/grunnleggende-ferdigheter-skrive
- https://psi.udir.no/ontologi/kl06/grunnleggende-ferdigheter-lese
- https://psi.udir.no/ontologi/kl06/grunnleggende-ferdigheter-regne
- https://psi.udir.no/ontologi/kl06/grunnleggende-ferdigheter-digitale
- https://psi.udir.no/ontologi/kl06/grunnleggende-ferdigheter-fritekst


##### Datatype for verdier
- **For json:** Array av [[språkversjonerte tekstobjekter|Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst]]
- **For json-ld/rdf/sparql:** String