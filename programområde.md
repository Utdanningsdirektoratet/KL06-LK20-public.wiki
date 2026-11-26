> Denne siden er en del av [[Ordliste]]

## Definisjon | Definition
- @nob: "programområde": _fastsatt pakke av fag med et gitt samlet årstimetall, som tas under et utdanningsprogram_
- @eng: "programme-area": _adopted package of subjects with a given total number of annual hours, taken under an education programme_

## Koder for programområder
- Mønster: ti posisjoner, der koden fylles ut med bindestreker bakerst, f.eks. BABAN3---- (Banemontørfaget)

### "programområde" i Grep
- "programomraade" er en egen type (grep-type) i datamodellen vår med URIen: "http://psi.udir.no/ontologi/kl06/programomraade"
- liste over programområder: https://data.udir.no/kl06/v201906/programomraader
- forekomster av grep-typen "programomraade" finner du som
  - **url-data** etter formen: "https:\/\/data.udir.no/kl06/v201906/programomraader/\<en gitt "kode"\>"
  - **uri** etter formen: "http:\/\/psi.udir.no/kl06/\<en gitt "kode"\>"
  - Se [[REST-dokumentasjon av programområde (json)|type_programomraade]] for beskrivelse av denne grep-typens egenskaper/properties

Merk at du kan bruke verdiene til både "url-data" og "uri" som globalt unike identifikatorer, ikke bare "id". Vi anbefaler "uri", siden den er _versjonsagnostisk_.

### Verdt å merke seg:
- Et programområde tilhører et [[utdanningsprogram]]. Samlet gir utdanningsprogrammene og programområdene [[tilbudsstrukturen|tilbudsstruktur]].
- Programområder har en type (egenskapen "programomraade-type": skole, bedrift eller særløp), og antall [[årstimer]] er angitt på programområdet.
- Programområder kobles til læreplaner og fagkoder via [[opplæringsfag]].

### Artikler som omtaler programområder:
- [[Tidligere navn på utdanningsprogram, programområder og merknader (og evt. senere utvidelser)|Tidligere-navn-på-utdanningsprogram,-programområder-og-merknader-(og-evt.-senere-utvidelser]]
