> Denne siden er en del av [[Ordliste]]
## Definisjon | Definition
-  @nob: "opplaeringsfag": _fag på et gitt årstrinn som kobler læreplanens kompetansemålsett til fagkoder og programområde, og som angir hva en gruppe elever, lærlinger, praksiskandidater eller deltakere skal undervises i_
- @eng: "teaching-subject": _subject at a given year level that links the curriculum's competence aim sets to subject codes and programme area, and that specifies what a group of pupils, apprentices, practice candidates or participants is to be taught_


**Merknad:** Opplæringsfag er ikke et offisielt begrep i Kunnskapsløftet, men et konsept Grep-teamet har laget som strukturelt «lim» mellom læreplansfæren og det administrative kodeverket. Eksempel fra dataene: ADI2Z01 «Nyanlegg», vg2, fagtype felles programfag, programområde NAAID2----, kompetansemålsett KMS354 og to fagkoder. Koden har mønsteret ABCnZnn (Z-koder).
### "opplaeringsfag" i Grep
- "opplaeringsfag" er en egen type (grep-type) i datamodellen vår med URIen: "http://psi.udir.no/ontologi/kl06/opplaeringsfag"
- liste over opplæringsfag: https://data.udir.no/kl06/v201906/opplaeringsfag
- forekomster av grep-typen "opplaeringsfag" finner du som 
  - **url-data** etter formen: "https:\/\/data.udir.no/kl06/v201906/opplaeringsfag/\<en gitt "kode"\>"
  - **uri** etter formen: "http:\/\/psi.udir.no/kl06/\<en gitt "kode"\>
  - Se [[REST-dokumentasjon av opplæringsfag (json)|type_opplaeringsfag]] for beskrivelse av denne grep-typens egenskaper/properties

Merk at du kan bruke verdiene til både "url-data" og "uri" som globalt unike identifikatorer, ikke bare "id". Vi anbefaler "uri", siden den er _versjonsagnostisk_.

## Koder for opplæringsfag:
- Mønster: ABCnZnn der ABC som regel er de tre første posisjonene (stamkoden) for tilhørende læreplankode, og n er et tall, f.eks. NOR1Z42
- Brukes både i LK06- og LK20-sammenheng
- Kodene kalles ofte internt for Z-koder på grunn av bokstaven Z i 5.-posisjonen i koden. De gjelder for "kompetansemålZett" (se definisjonen over). Litt gøy må vi få ha det også ;-)

### Verdt å merke seg:
Opplæringsfag er ikke et offisielt begrep i Kunnskapsløftet, men et konsept vi i Grep-teamet har oppfunnet/konstruert for å kunne bruke det som et strukturelt "lim" i datamodellen. Kort sagt limer det sammen læreplan-sfæren med det administrative kodeverket, slikt som tilbudsstrukturen (utdanningsprogram og programområder), fagkoder og vitnemålsmerknader. Denne limefunksjonen har opplæringsfag sammen med [[kompetansemålsett]].

#### 


### Artikler som omtaler opplæringsfag:
-  [[REST-dokumentasjon av opplæringsfag (json)|type_opplaeringsfag]]
-  [[Hvordan traversere fra fagkode til kompetansemål, og omvendt i REST?]] (fra [[Ofte stilte spørsmål]])