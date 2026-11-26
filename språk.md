> Denne siden er en del av [[Ordliste]]

## Definisjon | Definition
- @nob: "spraak": _digital representasjon i Grep av et språk eller en målform som en læreplan er tilgjengelig på, eller som tekst i Grep er skrevet på, identifisert med ISO 639-kode_
- @eng: "language": _digital representation in Grep of a language or written standard that a curriculum is available in, or that text in Grep is written in, identified by an ISO 639 code_


**Merknad:** Instanser: bokmål (nob), nynorsk (nno), nordsamisk (sme), sørsamisk (sma), lulesamisk (smj), engelsk (eng), fransk (fra), tysk (deu), spansk (spa) og italiensk (ita). Per i dag brukes bare nob, nno, eng, sme, sma og smj i «tilgjengelige-spraak» på læreplaner.
## Forekomster i dag
- `nob`: Bokmål
- `nno`: Nynorsk
- `sme`: Nordsamisk
- `eng`: Engelsk
- `smj`: Lulesamisk
- `sma`: Sørsamisk
- `fra`: Fransk
- `deu`: Tysk
- `spa`: Spansk
- `ita`: Italiensk

### "spraak" i Grep
- "spraak" er en egen type (grep-type) i datamodellen vår med URIen: "http://psi.udir.no/ontologi/kl06/spraak"
- liste over forekomster: https://data.udir.no/kl06/v201906/spraak
- forekomster av grep-typen "spraak" finner du som
  - **url-data** etter formen: "https:\/\/data.udir.no/kl06/v201906/spraak/\<en gitt "kode"\>"
  - **uri** etter formen: "http:\/\/psi.udir.no/kl06/\<en gitt "kode"\>"
  - Se [[REST-dokumentasjon av språk (json)|type_spraak]] for beskrivelse av denne grep-typens egenskaper/properties

Merk at du kan bruke verdiene til både "url-data" og "uri" som globalt unike identifikatorer, ikke bare "id". Vi anbefaler "uri", siden den er _versjonsagnostisk_.

### Verdt å merke seg:
- Brukes bl.a. av [[læreplan]] (egenskapen "tilgjengelige-spraak"). Språkkodene i språkversjonert tekst (f.eks. "nob", "nno") følger de samme kodene. Se også [[Om språk i Grep]].
