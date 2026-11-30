> For English, see [[udir:Revisjon|eng_udir_Revisjon]]

> Denne siden er en del av [[Overbegrep under Udir-navnerommet]]

> **Greps forslag til definisjon.** Dette er et overbegrep under Udir-navnerommet `psi.udir.no/ontologi`. Begrepet er ikke implementert teknisk i Grep. Det er ment som veiledning til å forstå begrepene i Grep i lys av et overordnet begrepsrammeverk i Udir.

# udir:Revisjon
- URI: `http://psi.udir.no/ontologi/Revisjon`
- term: revisjon

## Definisjon | Definition
- @nob: _utgave av en reform, med eget læreplanverk_
- @eng: _edition of a reform, with its own national curriculum framework_

**Merknad:** Kunnskapsløftet har to revisjoner: LK06 (først) og LK20 (fagfornyelsen). Samiske læreplanverk (LK06S og LK20S) er varianter innenfor revisjonen, ikke egne revisjoner.

## Forekomster (Greps forslag)
| Forekomst | URI | Type | Merknad |
|:---|:---|:---|:---|
| Kunnskapsløftet (KL06) | `http://psi.udir.no/ontologi/KL06` | reform | |
| LK06 | `http://psi.udir.no/ontologi/LK06` | revisjon 1 av KL06 | Læreplanverket for Kunnskapsløftet, innført fra 2006 |
| LK20 (fagfornyelsen) | `http://psi.udir.no/ontologi/LK20` | revisjon 2 av KL06 | Revisjonen av Kunnskapsløftet (fagfornyelsen), innført fra 2020 |

## Teknisk implementasjon i Grep
Det finnes ingen klasse eller egenskap for dette i Grep. Hvilken revisjon en type tilhører, framgår av navnet på typen:
- LK06: `laereplan, kompetansemaal, kompetansemaalsett, hovedomraade, programfag`
- LK20: `laereplan_lk20, kompetansemaal_lk20, kompetansemaalsett_lk20, kjerneelement_lk20, tverrfaglig_tema_lk20, grunnleggende_ferdighet_lk20, ordforklaring_lk20, verb_lk20` (suffikset `_lk20`)
- Typer som gjelder begge revisjonene (for eksempel [[fagkode]] og [[opplæringsfag]]) hører ikke til én revisjon.

Se [[KL06, LK06 og LK20 – hva er greia???]].

Definisjonene følger [Termlosen](https://data.norge.no/specification/termlosen).
