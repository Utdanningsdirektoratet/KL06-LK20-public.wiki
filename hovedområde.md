> Denne siden er en del av [[Ordliste]]

## Definisjon | Definition
- @nob: "hovedområde": _del av en læreplan (LK06) som deler det faglige innholdet inn i logiske blokker_
- @eng: "main-subject-area": _part of a curriculum (LK06) that divides the academic content into logical blocks_

## Koder for hovedområder
- Mønster: HO[løpenummer], f.eks. HO830

### "hovedområde" i Grep
- "hovedomraade" er en egen type (grep-type) i datamodellen vår med URIen: "http://psi.udir.no/ontologi/kl06/hovedomraade"
- liste over hovedområder: https://data.udir.no/kl06/v201906/hovedomraader
- forekomster av grep-typen "hovedomraade" finner du som
  - **url-data** etter formen: "https:\/\/data.udir.no/kl06/v201906/hovedomraader/\<en gitt "kode"\>"
  - **uri** etter formen: "http:\/\/psi.udir.no/kl06/\<en gitt "kode"\>"
  - Se [[REST-dokumentasjon av hovedområde (json)|type_hovedomraade]] for beskrivelse av denne grep-typens egenskaper/properties

Merk at du kan bruke verdiene til både "url-data" og "uri" som globalt unike identifikatorer, ikke bare "id". Vi anbefaler "uri", siden den er _versjonsagnostisk_.

### Verdt å merke seg:
- Hovedområder finnes bare i LK06-læreplaner. I LK20 er innholdet i stedet strukturert med blant annet [[kjerneelementer|kjerneelement]], og kompetansemål er ikke inndelt i hovedområder.
- Et hovedområde har ikke egen status, siden statusen følger tilhørende læreplans status. I REST finnes heller ikke noen baklengs-referanse fra hovedområdet til læreplanen; ta utgangspunkt i [[kompetansemålsett]] og læreplanens referanse til hovedområdene (se også eksempelet med SPARQL på [[siden om typen|type_hovedomraade]]).

### Artikler som omtaler hovedområder:
- [[KL06, LK06 og LK20 – hva er greia???]]
