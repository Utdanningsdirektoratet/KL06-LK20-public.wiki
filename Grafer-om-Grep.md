# Grafer om Grep
> **– En liten cheat sheet om hvordan Grep henger sammen**<br>
> I denne artikkelen presenterer vi en forenklet modell som beskriver innholdet i Grep, og du får lese litt om hvordan disse delene henger sammen, slik at det forhåpentligvis blir lettere å sette i gang med å bruke data fra Grep.

<img align="left" src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/grep_som_grafer_s_trsp.png"><br>

Om vi skulle lage en grafisk fremstilling av Grep, vil det være naturlig å dele dette inn i to grafer:

1. Læreplan-graf <br>Denne delen handler om alt som har med læreplanene i LK06 og LK20 å gjøre og innholdet i dem, slik som kompetansemålsett og kompetansemål.

2. Graf for administrativt kodeverk<br>Den andre delen består av administrative data, slik som fagkoder (med flere som typisk har med vurdering og vitnemål og annen dokumentasjon å gjøre), årstrinn og tilbudsstruktur med utdanningsprogram og underliggende programområder.

Listen over typer elementer i denne modellen er ikke uttømmende – dette er bare en forenklet illustrasjon som skal gi et hovedinntrykk over innholdet i Grep og hvordan disse elementene er relatert til hverandre. For å få en full oversikt over typene, kan du gå til [liste over alle typene i Grep](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/wiki/liste-over-alle-typene-i-Grep)). Alle disse typene har også en rekke properties/egenskaper, og beskrivelse av dem finner du på siden [Liste over properties/egenskaper i Grep](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/wiki/liste_properties).

På denne siden nøyer vi oss med å beskrive noen hovedprinsipper for hvordan du kan navigere rundt i Grep og hvilke prinsipper du bør vite om når du vil få oversikt over, hente og traversere data.

### Noen av de viktigste egenskapene
Her er en liste over de aller viktigste egenskapene som alle elementer i Grep har

- Egenskaper for identifikasjon (mer eller mindre unike)
  - "id": Globalt unike (UUID eller URI)
  - "kode": Unik i Grep (under navnerommene data.udir.no/kl06 og psi.udir.no/kl06)
  - "uri": Globalt unik URI
    - brukes til traversering (referanse) i RDF/SPARQL-sammenheng
  - "url-data": Globalt unik URI (fra v201906 versjonsspesifikk i navnerommet data.udir.no/kl06/v201906/)
    - brukes til traversering (referanse) i REST/json-sammenheng
- Egenskaper for referanser til andre objekter
  - enten som objekter eller lister/array
    - her er referansen de faste identifikator-egenskapene til de refererte objektene (følg "url-data" for REST, og "uri" for RDF/SPARQL for å gå til de objektet det refereres til)

Dette siste punktet er spesielt viktig å legge merke til i når du står på en av type-listene (f.eks https://data.udir.no/kl06/v201906/laereplaner-lk20/ som er liste over alle læreplaner av LK20-typen). Hvert objekt i dette store arrayet viser ikke hele læreplanen – de er bare referanser du må slå opp, enten via "url-data" eller "uri" (se også [[liste over alle typene i Grep]] for flere detaljer rundt dette.

**Eksempel på en referanse:**<br>
Nedenfor har vi et eksempel på en læreplan som erstatter en annen via egenskapen "erstatter":
```json
"erstatter": [
    {
      "kode": "SAS1-04",
      "uri": ["http://psi.udir.no/kl06/SAS1-04"](http://psi.udir.no/kl06/SAS1-04),
      "url-data": ["https://data.udir.no/kl06/v201906/laereplaner/SAS1-04"](https://data.udir.no/kl06/v201906/laereplaner/SAS1-04),
      "tittel": "Læreplan i samisk som andrespråk",
      "gyldighet": {
        "gyldig-fra": "2013-08-01T00:00:00",
        "gyldig-til": "2022-07-31T00:00:00"
      },
      "id": "uuid:2e4d7bd2-5954-4f11-9256-c063939cb69b",
      "grep-type": ["http://psi.udir.no/ontologi/kl06/laereplan"](http://psi.udir.no/ontologi/kl06/laereplan),
      "status": ["https://data.udir.no/kl06/v201906/status/status_utgaatt"](https://data.udir.no/kl06/v201906/status/status_utgaatt)
    }
  ]
```


Lykke til!

