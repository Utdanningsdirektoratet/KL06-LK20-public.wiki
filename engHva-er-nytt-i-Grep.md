> For Norwegian, see [[Hva er nytt i Grep]]

# What's new in Grep?
Here we describe what is new in Grep and has been completed, with the most recent change first. What we are working on next can be found under [[Further development|engVidereutvikling]], and the details of each change are on the pages linked below. The case pages (`GREPF-*`) have an English version at the bottom of each page.

**Do you want to keep track of changes in the data itself** (new or changed subject codes, curricula, etc.)? See the recipe [Follow changes in the data](engOppskrifter#7-follow-changes-in-the-data). Notices about technical changes are also sent in the Slack channel `#varslinger` ([[Contact us|eng_Ta-kontakt-med-oss]]).

## 2026
**API keys for the REST API.** Keys were launched on 1 June 2026, and from 1 October 2026 they are enforced: anonymous calls are limited by rate limiting. See [[API keys|engAPI-nøkler]] and [[Troubleshooting|engFeilsøking]].

**The SPARQL endpoints have moved to Apache Jena Fuseki** (9 November 2026, previously GraphDB). See the [SPARQL wiki](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki).

## 2025
**Preparatory education for adults (FOV) can now be identified directly** (June 2025). There are new values for subject type (`fagtype_fov`, short form "FV") and teaching level (`opplaeringsnivaa_fov`). Previously you had to combine the subject type `fagtype_grunnskolefag` with the tag `for_voksenopplaering`. The tags have been kept. See [GREPF-2601B](GREPF‐2601B#english).

**Expired LK20 curricula: competence aims and core elements get the status "expired"** (February 2025). Previously they were often listed as "published" even though the curriculum they belonged to had expired. See [GREPF-2596](GREPF‐2596#english).

**Expired curricula have a watermark and stamp, and PDF/A is available** (January 2025). Downloadable curricula have been harmonised between LK06 and LK20, and you can use the file extension `.pdfa` for PDF/A (without stamp and watermark, for long-term preservation). See [GREPF-2475](GREPF‐2475#english).

**New final assessment: "module assessment"** (December 2024). A new boolean property, `modulvurdering`, under the assessment scheme of subject codes, for assessment of modules in preparatory education for adults (FOV). See [GREPF-1983](GREPF‐1983#english).

## 2024
**Old API versions have been removed** (26 August 2024). Only v201906 is available. See [GREPF-2316](GREPF‐2316#english) and [[Versioning policy|engVersjoneringspolicy]].

**The change feed (`/endringer`) now covers LK20** (June 2024). You can filter on LK20 types, for example `type=laereplan_lk20`. See [GREPF-2372](GREPF‐2372#english) and [GREPF-2361](GREPF‐2361#english), and the recipe [Follow changes in the data](engOppskrifter#7-follow-changes-in-the-data).

**New assessment schemes for module-structured curricula** (May 2024): "Module assessment" and "Examination for participants". See [GREPF-2317](GREPF‐2317#english) and [[Modulstrukturerte læreplaner]] (in Norwegian).

**More lookup types have "status" in the detailed view** (April 2024). Previously, 16 lookup types (including type of examination arrangement, grade and expression of assessment) lacked status in the detailed view. See [GREPF-2290](GREPF‐2290#english).

**Replaces/replaced-by no longer have validity dates** (January 2024). The dates in the validity object under `erstatter` and `erstattes-av` on LK20 curricula have been removed, since they were the dates of the referenced object and not of the link. See [GREPF-2198](GREPF‐2198#english).

## 2023
**Module-structured curricula can be recognised in the data.** Several new properties were added:
- `laereplanstruktur` on LK20 curricula tells whether a curriculum is module-structured or not (November 2023, [GREPF-2141](GREPF-2141#english))
- `opprinnelige-planer` shows which curricula a module-structured curriculum is based on (September 2023, [GREPF-2096](GREPF‐2096#english))
- `hentet-fra` on competence aims shows which competence aim it was copied from (May 2023, [GREPF-2041](GREPF‐2041#english))

See also [[Modulstrukturerte læreplaner]] and [[Modulstrukturerte læreplaner for voksne]] (both in Norwegian).

**Expressions of assessment are linked to grades.** The property `tillatte-uttrykk` shows which grades an expression of assessment can be used with (September 2023). See [GREPF-2074](GREPF-2074#english).

**Helper objects have become types of their own** (May 2023). Objects that previously existed only inside other objects have been given types and URI lookup. See [GREPF-1945](GREPF-1945#english).

**Additional examination for deviating subjects** (April 2023). A new link between subject codes for additional examinations that are not part of the normal course of study, for example in the electrical trades. See [GREPF-1939](GREPF-1939#english).

## 2022
**Reuse of competence aims on revision.** `gjenbruk-av` on competence aims in a revised LK20 curriculum points to the competence aim in the previous revision, since the codes are no longer reused (October 2022). See [GREPF-1649](GREPF-1649#english) and [[property_gjenbruk-av]] (in Norwegian).

**URI lookup** (spring 2022). `uri` on all elements can now be looked up: a browser gets a page about the element, and if you add `.json` (or send `Accept: application/json`) you get JSON. See [[URI-oppslag]] and [[API for URI-oppslag|API-for-URI-oppslag]] (both in Norwegian).

**Previous names** (January 2022). You can look up previous names of education programmes, programme areas and notes that have changed their name but kept their code. See [GREPF-1403](GREPF-1403#english) and [[Tidligere navn på utdanningsprogram, programområder og merknader|Tidligere-navn-på-utdanningsprogram,-programområder-og-merknader-(og-evt.-senere-utvidelser]] (in Norwegian).

## 2021
**Dump of all of Grep** (October 2021). The whole dataset can be downloaded as a zip, in JSON or JSON-LD. See [[Dump|engDump]] and [GREPF-1250](GREPF-1250#english).

---
*An older and more technical overview, with all the case numbers: [[Further development|engVidereutvikling]]. The transition from v201802 to v201906 (2019) is described in the archived page [[Hva er nytt med v201906]] (in Norwegian).*
