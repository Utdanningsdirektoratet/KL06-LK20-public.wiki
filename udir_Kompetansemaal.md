> For English, see [[udir:Kompetansemaal|eng_udir_Kompetansemaal]]

> Denne siden er en del av [[Overbegrep under Udir-navnerommet]]

> **Greps forslag til definisjon.** Dette er et overbegrep under Udir-navnerommet `psi.udir.no/ontologi`. Begrepet er ikke implementert teknisk i Grep. Det er ment som veiledning til å forstå begrepene i Grep i lys av et overordnet begrepsrammeverk i Udir.

# udir:Kompetansemaal
- URI: `http://psi.udir.no/ontologi/Kompetansemaal`
- term: kompetansemål

## Definisjon | Definition
- @nob: _mål i en læreplan som angir en del av den kompetansen en elev, lærling, praksiskandidat eller deltaker skal ha oppnådd etter endt opplæring på et gitt nivå eller trinn_
- @eng: _aim in a curriculum that specifies part of the competence a pupil, apprentice, practice candidate or participant must have achieved after completing training at a given level or year level_

**Merknad:** Begrepet gjelder både i LK06 og LK20. Hvilke grupper det gjelder for, varierer med revisjonen (deltaker forekommer bare i LK20).

## Teknisk implementasjon i Grep
Begrepet er implementert i Grep som én klasse per revisjon (hver av dem en underklasse av `udir:Kompetansemaal`):
- `u:kompetansemaal` (LK06): [[kompetansemaal|type_kompetansemaal]]
- `u:kompetansemaal_lk20` (LK20): [[kompetansemaal_lk20|type_kompetansemaal_lk20]]

Se også ordliste-oppslag på [[kompetansemål]].

Definisjonene følger [Termlosen](https://data.norge.no/specification/termlosen).
