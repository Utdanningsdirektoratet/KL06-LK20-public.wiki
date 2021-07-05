# Liste over alle typene i Grep
Nedenfor har vi listet opp alle typene (klassene) i Greps datamodell (se tabellen nedenfor). Når du slår opp en forekomst av en type, for eksempel https://data.udir.no/kl06v201906/laereplaner-lk20/NOR01-06, vil du se at den har en egenskap som heter "grep-type" med verdien  "http://psi.udir.no/ontologi/kl06/laereplan_lk20" (legg merke til at verdien her er en URI (identifikator) og ikke en URL (locator) foreløpig. Vi har en oppgave på at disse URIene skal kunne resolve, men vi har ingen dato for når vi kan levere dette).

## Liste over forekomster av grep-typene
I den høyre kolonnen i tabellen nedenfor, har vi også lenket opp alle typene med lenke til liste over forekomster av den aktuelle typen. URLene er etter formen `https://data.udir.no/kl06/v201906/[plural av navnet på grep-typen]`. En gitt forekomst av en type vil da få URL etter formen `https://data.udir.no/kl06/v201906/[plural av navnet på grep-typen]/[koden til forekomsten]`, f.eks.: https://data.udir.no/kl06/v201906/laereplaner-lk20/NOR01-06.

En annen ting det kan være verdt å merke seg, er at arrayet av en type viser bare noen av egenskapene for hver type – ikke alle. I hovedsak vises først de identifiserende egenskapene
- id
- kode
- uri
- url-data

og videre språkversjonert tittel, og til slutt et knippe annen vital informasjon det kan være verdt å sortere på i søk, slik som 
- grep-type
- status
- sist-endret
- gyldig-fra (for de typene som har denne egenskapen) og
- gyldig-til (for de typene som har denne egenskapen)

For å få fram alle dataene til en forekomst, må du følge/slå opp/traversere URLen til verdien til egenskapen 'url-data' hvis du bruker det vanlige REST APIet, eller 'uri' for de som bruker [RDF/SPARQL](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki).

## Her er tabell over alle grep-typene:
| Grep-type | URL til liste over forekomster av type (json-array) |
| :---   | :--- |
| fagkategori | [fagkategorier](https://data.udir.no/kl06/v201906/fagkategorier) |
| fagkode | [fagkoder](https://data.udir.no/kl06/v201906/fagkoder) |
| fagomraade | [fagomraader](https://data.udir.no/kl06/v201906/fagomraader) |
| fagtype | [fagtyper](https://data.udir.no/kl06/v201906/fagtyper) |
| grunnleggende_ferdighet_lk20 | [grunnleggende-ferdigheter-lk20](https://data.udir.no/kl06/v201906/grunnleggende-ferdigheter-lk20) |
| hovedomraade | [hovedomraader](https://data.udir.no/kl06/v201906/hovedomraader) (gjelder kun LK06-læreplaner) |
| karakter | [karakterer](https://data.udir.no/kl06/v201906/karakterer) |
| kjerneelement_lk20 | [kjerneelementer-lk20](https://data.udir.no/kl06/v201906/kjerneelementer-lk20) |
| kompetansemaal | [kompetansemaal](https://data.udir.no/kl06/v201906/kompetansemaal) |
| kompetansemaal_lk20 | [kompetansemaal-lk20](https://data.udir.no/kl06/v201906/kompetansemaal-lk20) |
| kompetansemaalsett | [kompetansemaalsett](https://data.udir.no/kl06/v201906/kompetansemaalsett) |
| kompetansemaalsett_lk20 | [kompetansemaalsett-lk20](https://data.udir.no/kl06/v201906/kompetansemaalsett-lk20) |
| laereplan | [laereplaner](https://data.udir.no/kl06/v201906/laereplaner) |
| laereplan_lk20 | [laereplaner-lk20](https://data.udir.no/kl06/v201906/laereplaner-lk20) |
| merkelapp | [merkelapper](https://data.udir.no/kl06/v201906/merkelapper) |
| merknad | [merknader](https://data.udir.no/kl06/v201906/merknader) |
| opplaeringsfag | [opplaeringsfag](https://data.udir.no/kl06/v201906/opplaeringsfag) |
| opplaeringsnivaa | [opplaeringsnivaa](https://data.udir.no/kl06/v201906/opplaeringsnivaa) |
| ordforklaring_lk20 | [ordforklaringer-lk20](https://data.udir.no/kl06/v201906/ordforklaringer-lk20) |
| programfag | [programfag](https://data.udir.no/kl06/v201906/programfag) (gjelder kun LK06-læreplaner) |
| programomraade | [programomraader](https://data.udir.no/kl06/v201906/programomraader) |
| semester | [semester](https://data.udir.no/kl06/v201906/semester) |
| spraak | [spraak](https://data.udir.no/kl06/v201906/spraak) |
| status | [status](https://data.udir.no/kl06/v201906/status) |
| tverrfaglig_tema_lk20 | [tverrfaglige-temaer-lk20](https://data.udir.no/kl06/v201906/[tverrfaglige-temaer-lk20) |
| utdanningsprogram | [utdanningsprogram](https://data.udir.no/kl06/v201906/utdanningsprogram) |
| verb_lk20 | [verb-lk20](https://data.udir.no/kl06/v201906/verb-lk20) |
| aarstrinn | [aarstrinn](https://data.udir.no/kl06/v201906/aarstrinn) |
