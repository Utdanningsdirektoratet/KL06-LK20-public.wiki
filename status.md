> Denne siden er en del av [[Ordliste]]

## Definisjon | Definition
- @nob: "status": _markering av om et element er publisert (del av gjeldende tilbud) eller utgått (ikke lenger tilbudt)_
- @eng: "status": _marking of whether an element is published (part of the current offer) or expired (no longer offered)_

## Forekomster i dag
- `status_under_arbeid`: Under Arbeid
- `status_til_revidering`: Til Revidering
- `status_publisert`: Publisert
- `status_utgaatt`: Utgått
- `status_ugyldig`: Ugyldig

### "status" i Grep
- "status" er en egen type (grep-type) i datamodellen vår med URIen: "http://psi.udir.no/ontologi/kl06/status"
- liste over forekomster: https://data.udir.no/kl06/v201906/status
- forekomster av grep-typen "status" finner du som
  - **url-data** etter formen: "https:\/\/data.udir.no/kl06/v201906/status/\<en gitt "kode"\>"
  - **uri** etter formen: "http:\/\/psi.udir.no/kl06/\<en gitt "kode"\>"
  - Se [[REST-dokumentasjon av status (json)|type_status]] for beskrivelse av denne grep-typens egenskaper/properties

Merk at du kan bruke verdiene til både "url-data" og "uri" som globalt unike identifikatorer, ikke bare "id". Vi anbefaler "uri", siden den er _versjonsagnostisk_.

### Verdt å merke seg:
- Typen brukes som verdi i egenskapen [[status|property_status]], som finnes på de fleste andre typer. I de åpne dataene brukes bare "publisert" og "utgått".
