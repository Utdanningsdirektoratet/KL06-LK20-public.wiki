> For Norwegian, see [[Navnekonvensjoner]]

# Naming conventions in Grep
> The patterns on this page are taken from the data in v201906.

This page describes how types, lists, properties and codes are named in Grep, and which exceptions you should know about. The aim is that you can guess the right name, and know when you cannot guess.

## Common to all names
- The names are Norwegian and written in lower case.
- Æ, ø and å are written `ae`, `oe` and `aa`: `laereplan`, `loepstype`, `opplaeringsnivaa`.
- Names, addresses and properties do not change within a version of the API (v201906), even when they are inconsistent. Changing them would break the API contract. See [[Versioning policy|engVersjoneringspolicy]].

## Types (grep-type)
- Words in the type name are separated by an underscore: `grunnleggende_ferdighet_lk20`, `tidligere_navn`.
- Types that belong to the LK20 curricula have the suffix `_lk20`: `laereplan_lk20`, `kompetansemaal_lk20`, `kjerneelement_lk20`.
- The type is given in `grep-type` as a URI: `http://psi.udir.no/ontologi/kl06/laereplan_lk20`. See the [[List of all types in Grep|engListe-over-alle-typene-i-Grep]].

## Lists (addresses in REST)
The list of instances of a type has the address `https://data.udir.no/kl06/v201906/<list>`. The list name cannot always be derived from the type name:
- As a rule, the list name is the type name in the (Norwegian) plural: `fagkoder`, `laereplaner`, `merknader`.
- In list names, words are separated by a hyphen, not an underscore: `laereplaner-lk20`, `grunnleggende-ferdigheter-lk20`, `tidligere-navn`.
- Many lists have the singular form, or a name that is the same in the singular and the plural: `dokumenttype`, `loepstype`, `oppgave`, `opplaeringsnivaa`, `status`, `kompetansemaal`, `utdanningsprogram`.

Full overview, with an example code for each type:

| Type | List | Example code |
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

See also the recipe [Find the right list address](engOppskrifter#find-the-right-list-address).

## Properties
- Words in property names are separated by a hyphen: `url-data`, `tilhoerer-laereplan`, `sist-endret`. None of the 120 top-level properties in REST has an underscore or capital letters.
- **Exception:** In some lists the reference is called `tilhoerer_laereplan` and `tilhoerer_utdanningsprogram`, with an underscore. See [[Troubleshooting|engFeilsøking]].
- References to other objects are named either after what they point to (`fagtype`, `etter-fag`, `tilhoerer-laereplan`) or have the suffix `-referanse`/`-referanser` (`laereplan-referanse`, `fagkode-referanser`, `programomraader-referanse`).
- In RDF/SPARQL the properties have the same names, with the prefix `u:` (`http://psi.udir.no/ontologi/kl06/`). Some properties exist only in RDF, because nested structures in JSON are flattened, for example `u:vurderingsordning-standpunkt` and properties with the suffix `-elev`/`-privatist`. See [[Types and properties in Grep; REST vs SPARQL|engTyper-og-egenskaper-i-Grep;-REST-vs-SPARQL]].
- English labels, such as `subject-code`<sup>@eng</sup>, are given in the wiki to help you understand the names. They cannot be used in the API.

## Codes (`kode`)
| Kind of element | Pattern | Examples |
|---|---|---|
| Curriculum (LK06 and LK20) | subject abbreviation, number, hyphen, revision | `NOR1-05` (LK06), `NOR01-08` (LK20) |
| Content of curricula | prefix + serial number | `K18067` (competence aim LK06), `KM14176`, `KMS1000`, `KV1109`, `KE1812`, `GF1`, `TT1`, `HO830`, `PF66`, `OF9`, `VERB20` |
| Subject code | letters and digits | `NOR1260` |
| Training subject | letters and digits, with `Z` | `NOR1Z63` |
| Programme area | ten characters, padded with `-` | `BABAN3----` |
| Education programme | two letters | `BA` |
| Note | `FAM` (subject note) or `VMM` (diploma note) + number | `FAM60`, `VMM44` |
| Subject category, subject area | prefix + number | `FKAT100`, `FOMR101` |
| Code values | `<type>_<value>` | `status_publisert`, `fagtype_fellesfag`, `eksamensform_1`, `semester_hoest_2006` |

**Exceptions among the code values:**
- Year levels have partly `aarstrinn1`–`aarstrinn10`, partly `vg1`–`vg3` and `aarstrinn_vg4`. See [[Om bruken av vg4 som årstrinn]] (in Norwegian).
- Languages use ISO 639 codes (`nob`, `nno`, `sme`, `eng`).
- Tags have codes without a type prefix (`avviksfag`).

In LK20, codes are not reused when a curriculum is revised. A competence aim that is carried over gets a new code and a `gjenbruk-av` reference to the old one. See [[property_gjenbruk-av]] (in Norwegian).

## Identifiers
| Property | Pattern | Example |
|---|---|---|
| `uri` | `http://psi.udir.no/kl06/<kode>` | `http://psi.udir.no/kl06/NOR01-08` |
| `url-data` | `https://data.udir.no/kl06/v201906/<list>/<kode>` | `https://data.udir.no/kl06/v201906/laereplaner-lk20/NOR01-08` |
| `grep-type` | `http://psi.udir.no/ontologi/kl06/<type>` | `http://psi.udir.no/ontologi/kl06/laereplan_lk20` |

See also [[REST (json)|engREST-(json)]] and [[URI lookup|engURI-oppslag]].
