> For English, see [[Naming conventions in Grep|engNavnekonvensjoner]]

# Navnekonvensjoner i Grep
> Mønstrene på denne siden er hentet fra dataene i v201906.

Denne siden beskriver hvordan typer, lister, egenskaper og koder er navngitt i Grep, og hvilke unntak du bør kjenne til. Hensikten er at du skal kunne gjette riktig navn, og vite når du ikke kan gjette.

## Felles for alle navn
- Navnene er norske og skrives med små bokstaver.
- Æ, ø og å skrives `ae`, `oe` og `aa`: `laereplan`, `loepstype`, `opplaeringsnivaa`.
- Navn, adresser og egenskaper endres ikke innenfor en versjon av APIet (v201906), selv om de er inkonsekvente. Å endre dem ville brutt API-kontrakten. Se [[Versjoneringspolicy]].

## Typer (grep-type)
- Ord i typenavnet skilles med understrek: `grunnleggende_ferdighet_lk20`, `tidligere_navn`.
- Typer som hører til LK20-læreplanene, har endelsen `_lk20`: `laereplan_lk20`, `kompetansemaal_lk20`, `kjerneelement_lk20`.
- Typen står i `grep-type` som en URI: `http://psi.udir.no/ontologi/kl06/laereplan_lk20`. Se [[Liste over alle typene i Grep]].

## Lister (adresser i REST)
Listen over forekomster av en type har adressen `https://data.udir.no/kl06/v201906/<liste>`. Listenavnet kan ikke alltid utledes av typenavnet:
- Som regel er listenavnet typenavnet i flertall: `fagkoder`, `laereplaner`, `merknader`.
- I listenavn skilles ordene med bindestrek, ikke understrek: `laereplaner-lk20`, `grunnleggende-ferdigheter-lk20`, `tidligere-navn`.
- Mange lister har entallsform, eller et navn som er likt i entall og flertall: `dokumenttype`, `loepstype`, `oppgave`, `opplaeringsnivaa`, `status`, `kompetansemaal`, `utdanningsprogram`.

Fullstendig oversikt, med et eksempel på kode for hver type:

| Type | Liste | Eksempel på kode |
|---|---|---|
| `dokumenttype` | `dokumenttype` | `dokumenttype_kompetansebevis` |
| `eksamensform` | `eksamensformer` | `eksamensform_1` |
| `eksamensordning` | `eksamensordninger` | `eksamensordning_1` |
| `fagkategori` | `fagkategorier` | `FKAT100` |
| `fagkode` | `fagkoder` | `AAORS01` |
| `fagomraade` | `fagomraader` | `FOMR101` |
| `fagtype` | `fagtyper` | `fagtype_felles_programfag` |
| `grunnleggende_ferdighet_lk20` | `grunnleggende-ferdigheter-lk20` | `GF1` |
| `hovedomraade` | `hovedomraader` | `HO1` |
| `karakter` | `karakterer` | `karakter_1` |
| `kjerneelement_lk20` | `kjerneelementer-lk20` | `KE1` |
| `kompetansemaal` | `kompetansemaal` | `K1` |
| `kompetansemaal_lk20` | `kompetansemaal-lk20` | `KM1` |
| `kompetansemaalsett` | `kompetansemaalsett` | `KMS1` |
| `kompetansemaalsett_lk20` | `kompetansemaalsett-lk20` | `KV1` |
| `laereplan` | `laereplaner` | `ADI2-01` |
| `laereplan_lk20` | `laereplaner-lk20` | `AKT02-04` |
| `laereplanstruktur` | `laereplanstruktur` | `laereplanstruktur_1` |
| `loepstype` | `loepstype` | `loepstype_kryssloep` |
| `merkelapp` | `merkelapper` | `avviksfag` |
| `merknad` | `merknader` | `FAM00` |
| `merknadstype` | `merknadstype` | `merknadstype_fagmerknad` |
| `oppgave` | `oppgave` | `oppgave_lokal` |
| `opplaeringsfag` | `opplaeringsfag` | `ADI2Z01` |
| `opplaeringsnivaa` | `opplaeringsnivaa` | `opplaeringsnivaa_fov` |
| `opplaeringssted` | `opplaeringssted` | `opplaeringssted_bedrift` |
| `ordforklaring_lk20` | `ordforklaringer-lk20` | `OF1` |
| `programfag` | `programfag` | `PF1` |
| `programomraade` | `programomraader` | `BAAMF3----` |
| `programomraadetype` | `programomraadetype` | `programomraadetype_bedrift` |
| `semester` | `semester` | `semester_hoest_2006` |
| `sensur` | `sensur` | `sensur_lokal` |
| `sluttkompetanse` | `sluttkompetanse` | `sluttkompetanse_fagbrev` |
| `spraak` | `spraak` | `deu` |
| `spraaknivaa` | `spraaknivaa` | `spraaknivaa_i` |
| `status` | `status` | `status_publisert` |
| `tidligere_navn` | `tidligere-navn` | `tidligere_navn_1` |
| `trekkordning` | `trekkordninger` | `trekkordning_1` |
| `tverrfaglig_tema_lk20` | `tverrfaglige-temaer-lk20` | `TT1` |
| `utdanningsprogram` | `utdanningsprogram` | `BA` |
| `utdanningsprogramtype` | `utdanningsprogramtype` | `utdanningsprogramtype_studieforberedende` |
| `verb_lk20` | `verb-lk20` | `VERB1` |
| `vurderingsuttrykk` | `vurderingsuttrykk` | `vurderingsuttrykk_bestaatt_ikke_bestaatt` |
| `aarstrinn` | `aarstrinn` | `aarstrinn1` |

Se også oppskriften [Finn riktig listeadresse](Oppskrifter#finn-riktig-listeadresse).

## Egenskaper
- Ord i egenskapsnavn skilles med bindestrek: `url-data`, `tilhoerer-laereplan`, `sist-endret`. Ingen av de 120 egenskapene på toppnivå i REST har understrek eller store bokstaver.
- **Unntak:** I noen lister heter referansen `tilhoerer_laereplan` og `tilhoerer_utdanningsprogram`, med understrek. Se [[Feilsøking]].
- Referanser til andre objekter heter enten det de peker på (`fagtype`, `etter-fag`, `tilhoerer-laereplan`) eller har endelsen `-referanse`/`-referanser` (`laereplan-referanse`, `fagkode-referanser`, `programomraader-referanse`).
- I RDF/SPARQL har egenskapene samme navn, med prefikset `u:` (`http://psi.udir.no/ontologi/kl06/`). Noen egenskaper finnes bare i RDF, fordi nøstede strukturer i JSON blir flatet ut, for eksempel `u:vurderingsordning-standpunkt` og egenskaper med endelsen `-elev`/`-privatist`. Se [[Typer og egenskaper i Grep; REST vs SPARQL]].
- Engelske etiketter, som `subject-code`<sup>@eng</sup>, står i wikien som hjelp til å forstå navnene. De kan ikke brukes i APIet.

## Koder (`kode`)
| Slags element | Mønster | Eksempler |
|---|---|---|
| Læreplan (LK06 og LK20) | fagforkortelse, nummer, bindestrek, revisjon | `NOR1-05` (LK06), `NOR01-08` (LK20) |
| Innhold i læreplaner | prefiks + løpenummer | `K18067` (kompetansemål LK06), `KM14176`, `KMS1000`, `KV1109`, `KE1812`, `GF1`, `TT1`, `HO830`, `PF66`, `OF9`, `VERB20` |
| Fagkode | bokstaver og tall | `NOR1260` |
| Opplæringsfag | bokstaver og tall, med `Z` | `NOR1Z63` |
| Programområde | ti tegn, fylt ut med `-` | `BABAN3----` |
| Utdanningsprogram | to bokstaver | `BA` |
| Merknad | `FAM` (fagmerknad) eller `VMM` (vitnemålsmerknad) + nummer | `FAM60`, `VMM44` |
| Fagkategori, fagområde | prefiks + nummer | `FKAT100`, `FOMR101` |
| Kodeverdier | `<type>_<verdi>` | `status_publisert`, `fagtype_fellesfag`, `eksamensform_1`, `semester_hoest_2006` |

**Unntak blant kodeverdiene:**
- Årstrinn har dels `aarstrinn1`–`aarstrinn10`, dels `vg1`–`vg3` og `aarstrinn_vg4`. Se [[Om bruken av vg4 som årstrinn]].
- Språk bruker ISO 639-koder (`nob`, `nno`, `sme`, `eng`).
- Merkelapper har koder uten typeprefiks (`avviksfag`).

I LK20 gjenbrukes ikke koder når en læreplan revideres. Et kompetansemål som videreføres, får ny kode og en `gjenbruk-av`-referanse til det gamle. Se [[property_gjenbruk-av]].

## Identifikatorer
| Egenskap | Mønster | Eksempel |
|---|---|---|
| `uri` | `http://psi.udir.no/kl06/<kode>` | `http://psi.udir.no/kl06/NOR01-08` |
| `url-data` | `https://data.udir.no/kl06/v201906/<liste>/<kode>` | `https://data.udir.no/kl06/v201906/laereplaner-lk20/NOR01-08` |
| `grep-type` | `http://psi.udir.no/ontologi/kl06/<type>` | `http://psi.udir.no/ontologi/kl06/laereplan_lk20` |

Se også [[REST (json)]] og [[URI-oppslag]].
