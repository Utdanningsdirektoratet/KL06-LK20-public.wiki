> Denne siden er en del av [[Ordliste]]

## Definisjon | Definition
- @nob: "fagkategori": _faglig innholdskategori for statistisk bruk, som grupperer fagområder_
- @eng: "subject-category": _academic content category for statistical purposes that groups subject areas_


**Merknad:** Eksempel: Estetiske fag. Fagområdene ligger under fagkategoriene (se egenskapen «fagkategori»).
## Koder for fagkategorier
- Mønster: FKAT[tresifret tall], f.eks. FKAT500 (Realfag)
- Det er åtte fagkategorier: Estetiske fag, Historie og samfunn, Mat, helse og idrett, Norsk og morsmål, Realfag, Religion og livssyn, Språkfag og Andre fag.

### "fagkategori" i Grep
- "fagkategori" er en egen type (grep-type) i datamodellen vår med URIen: "http://psi.udir.no/ontologi/kl06/fagkategori"
- liste over fagkategorier: https://data.udir.no/kl06/v201906/fagkategorier
- forekomster av grep-typen "fagkategori" finner du som
  - **url-data** etter formen: "https:\/\/data.udir.no/kl06/v201906/fagkategorier/\<en gitt "kode"\>"
  - **uri** etter formen: "http:\/\/psi.udir.no/kl06/\<en gitt "kode"\>"
  - Se [[REST-dokumentasjon av fagkategori (json)|type_fagkategori]] for beskrivelse av denne grep-typens egenskaper/properties

Merk at du kan bruke verdiene til både "url-data" og "uri" som globalt unike identifikatorer, ikke bare "id". Vi anbefaler "uri", siden den er _versjonsagnostisk_.

### Verdt å merke seg:
- Fagkategori er øverste nivå i en todelt gruppering til statistisk bruk. Under hver fagkategori ligger flere [[fagområder|fagområde]], som igjen grupperer [[opplæringsfag]].
