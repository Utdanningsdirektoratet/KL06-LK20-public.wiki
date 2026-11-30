> English: [[Superordinate concepts in the Udir namespace|engOverbegrep-under-Udir-navnerommet]]

# Overbegrep under Udir-navnerommet

> **Greps forslag til definisjon.** Dette er et overbegrep under Udir-navnerommet `psi.udir.no/ontologi`. Begrepet er ikke implementert teknisk i Grep. Det er ment som veiledning til å forstå begrepene i Grep i lys av et overordnet begrepsrammeverk i Udir.

Grep har sin egen ontologi i navnerommet `http://psi.udir.no/ontologi/kl06/` (prefiks `u:`). Noen begreper i Grep gjelder på tvers av revisjonene i Kunnskapsløftet (LK06 og LK20), og hører ved siden av det i prinsippet hjemme i et mer generelt begrepsrammeverk i Udir, i navnerommet `http://psi.udir.no/ontologi/` (prefiks `udir:`). Her beskriver vi Greps forslag til slike overbegrep.

## Hva dette er, og ikke er
- Det er **Greps forslag til definisjoner**, skrevet slik at de kan stå under Udir-paraplyen som generelle begreper.
- Det er **ikke implementert teknisk**: overbegrepene finnes ikke som klasser i Greps data eller i REST-APIet.
- Det er **veiledning**: formålet er å forstå begrepene i Grep i lys av et overordnet begrepsrammeverk.
- Definisjonene følger [Termlosen](https://data.norge.no/specification/termlosen).
- Forslaget finnes også som Turtle-fil: [udir-forslag.ttl](https://raw.githubusercontent.com/wiki/Utdanningsdirektoratet/KL06-LK20-public/ontologi/udir-forslag.ttl). Greps egen ontologi (`u:`) finnes i [grep.ttl](https://raw.githubusercontent.com/wiki/Utdanningsdirektoratet/KL06-LK20-public/ontologi/grep.ttl).

## Sider
- [[udir:Laereplan|udir_Laereplan]] (læreplan)
- [[udir:Kompetansemaal|udir_Kompetansemaal]] (kompetansemål)
- [[udir:Kompetansemaalsett|udir_Kompetansemaalsett]] (kompetansemålsett)
- [[udir:Reform|udir_Reform]] (reform)
- [[udir:Revisjon|udir_Revisjon]] (revisjon)

## Overbegrep
| Begrep | Definisjon | Teknisk implementasjon i Grep |
|:---|:---|:---|
| [udir:Laereplan](udir_Laereplan) | forskrift i læreplanverket som uttrykker den samlede kompetansen en elev, lærling, lærekandidat eller deltaker skal ha etter endt opplæring på et gitt nivå eller trinn i ett eller flere fag | [u:laereplan](type_laereplan) (LK06), [u:laereplan_lk20](type_laereplan_lk20) (LK20) |
| [udir:Kompetansemaal](udir_Kompetansemaal) | mål i en læreplan som angir en del av den kompetansen en elev, lærling, praksiskandidat eller deltaker skal ha oppnådd etter endt opplæring på et gitt nivå eller trinn | [u:kompetansemaal](type_kompetansemaal) (LK06), [u:kompetansemaal_lk20](type_kompetansemaal_lk20) (LK20) |
| [udir:Kompetansemaalsett](udir_Kompetansemaalsett) | sett med kompetansemål som gjelder for angitte trinn eller nivåer | [u:kompetansemaalsett](type_kompetansemaalsett) (LK06), [u:kompetansemaalsett_lk20](type_kompetansemaalsett_lk20) (LK20) |
| [udir:Reform](udir_Reform) | omfattende, planlagt endring av innholdet, strukturen eller organiseringen av utdanningssystemet | ingen klasse |
| [udir:Revisjon](udir_Revisjon) | utgave av en reform, med eget læreplanverk | ingen klasse (revisjonen framgår av typenavnene) |

## Begreper uten overbegrep
- Begreper som bare finnes i én revisjon (for eksempel [[kjerneelement]], [[tverrfaglig tema]], [[grunnleggende ferdighet]], [[ordforklaring]] og [[verb]] i LK20, og [[hovedområde]] og [[programfag]] i LK06) er selv begrepet, og har ikke noe overbegrep.
- [[Hovedområde]] (LK06) og [[kjerneelement]] (LK20) har en lignende plass i læreplanen, men regnes som ulike begreper. Det finnes ingen kobling mellom dem.
- Begreper som allerede gjelder begge revisjonene (for eksempel [[fagkode]] og [[opplæringsfag]]) trenger ikke noe overbegrep.

## Bakgrunn: ontologiarbeidet
Overbegrepene kommer fra arbeidet med en ontologi for Grep, som er beskrevet i SPARQL-wikien:
- [Ontologi for Grep](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Ontologi-for-Grep) samler artiklene om ontologien.
- [Eksperimentering med Ontologi, versjon 0.1](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Eksperimentering-med-Ontologi,-versjon-0.1) (2024) er det første utkastet der overbegrepene er listet opp: `udir:Laereplan`, `udir:Kompetansemaal` og `udir:Kompetansemaalsett`, med typene for LK06 og LK20 som underklasser. Artikkelen er merket utgått, men viser tankegangen.
- I [Grep-sandkassen](https://sparql.mjolne.com/dokumentasjon?endepunkt=Sandkassen) er overbegrepene lastet inn sammen med Grep-dataene, slik at du kan prøve dem ut med SPARQL, for eksempel ved å spørre etter alle forekomster av `udir:Laereplan` og få læreplaner fra både LK06 og LK20.

Se også [[Ordliste]] og [[Liste over alle typene i Grep]].
