> Denne siden er en del av [[Ordliste]]

## Definisjon | Definition
- @nob: "fagområde": _faglig innholdskategori for statistisk bruk, som grupperer opplæringsfag og hører under en fagkategori_
- @eng: "subject-area": _academic content category for statistical purposes that groups teaching subjects and belongs to a subject category_

## Koder for fagområder
- Mønster: FOMR[tresifret tall], f.eks. FOMR101 (Andre fag - musikk, dans og drama). Første siffer viser hvilken [[fagkategori]] fagområdet hører til.

### "fagomraade" i Grep
- "fagomraade" er en egen type (grep-type) i datamodellen vår med URIen: "http://psi.udir.no/ontologi/kl06/fagomraade"
- liste over fagområder: https://data.udir.no/kl06/v201906/fagomraader
- forekomster av grep-typen "fagomraade" finner du som
  - **url-data** etter formen: "https:\/\/data.udir.no/kl06/v201906/fagomraader/\<en gitt "kode"\>"
  - **uri** etter formen: "http:\/\/psi.udir.no/kl06/\<en gitt "kode"\>"
  - Se [[REST-dokumentasjon av fagområde (json)|type_fagomraade]] for beskrivelse av denne grep-typens egenskaper/properties

Merk at du kan bruke verdiene til både "url-data" og "uri" som globalt unike identifikatorer, ikke bare "id". Vi anbefaler "uri", siden den er _versjonsagnostisk_.

### Verdt å merke seg:
- Hvert fagområde har en referanse til sin overordnede fagkategori (egenskapen "fagkategori").
- [[Opplæringsfag]] peker på fagområdene via egenskapen "fagomraade-referanser".
