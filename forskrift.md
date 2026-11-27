> Denne siden er en del av [[Ordliste]]

## Definisjon | Definition
- @nob: "forskrift": _boolsk egenskap som angir at et objekt eller en tekst i en læreplan har status som forskrift_
- @eng: "regulation": _Boolean property indicating that an object or a text in a curriculum has the status of a regulation (forskrift)_

## Bruken av "forskrift" som egenskap i Grep
Læreplanene i Kunnskapsløftet (både LK06 og LK20) har status som forskrift i Norge. I LK20-planer har vi fått inn de nye elementene "kjerneelementer", "tverrfaglige temaer", og "grunnleggende ferdigheter". Når du leser disse løpende i teksten, har de status som forskrift, men når de er henvist til i koblinger fra kompetansemål, har de ikke den denne statusen. Derfor har vi synliggjort dette ved å sette inn en boolsk egenskap der hvor objektet har status som forskrift.

### Eksempel:
- I læreplanen [NOR01-06](https://data.udir.no/kl06/v201906/laereplaner-lk20/NOR01-06), Norsk, vil du se at alle objekter som har med tverrfaglige temaer å gjøre, har "forskrift": true
- I kompetansemålet [KM1260](https://data.udir.no/kl06/v201906/kompetansemaal-lk20/KM1260) har selve kompetansemålteksten status som forskrift, men ingen av de tilknyttede elementene (kjerneelementer, tverrfaglige temaer, eller grunnleggende ferdigheter). Disse koblingene er lagt til som støtte til læreplanen.

Se også [[#Forskriftstekst|Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst]]