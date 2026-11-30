> For Norwegian, see [[Videreutvikling]]

# Further development

We are continuously developing Grep. Much of what we do is not directly visible to data consumers and is about operations and efficiency, as well as the underlying systems for curriculum development and administration of the other code sets. We do not write much about that here. Below we list what is of more direct use to our data consumers.

> See also the development of the [RDF/SPARQL interface](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Videreutvikling) (in Norwegian)
>
> Would you rather read about what is finished and new, written as short articles? See [[What's new in Grep?|engHva-er-nytt-i-Grep]].

# What we are working on:
## Larger epics
- ✔️ [[API keys|engAPI-nøkler]] for our REST API: launched on 1 June 2026, and enforced from 1 October 2026 (anonymous calls are limited by rate limiting)
- ✔️ Our SPARQL endpoints moved to Apache Jena Fuseki on 9 November 2026 (previously GraphDB). See the [RDF/SPARQL wiki](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/engHome)
- ✔️ [[Module-structured curricula|Modulstrukturerte-læreplaner]] (in Norwegian; in cooperation with HK-dir)
- 📅 Ontology/terminology with definitions (being tested, [see the article in our SPARQL wiki](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Ontologi-for-Grep), in Norwegian. We may also go for [SKOS](https://data.norge.no/specification/skos-ap-no-begrep/))

## Miscellaneous
- 🧠 [[grepGPT]] (in Norwegian): We are testing a GPT of our own for Grep data

## Change log
> _"GREPF-nnnn"_ below can be seen as "our reference"<br>
> Newest first

> The pages behind each GREPF reference are **dated history**. They describe what was decided and how it was solved when the change went into production, and have not been updated to the current state. For current documentation, see the [[List of all types in Grep|engListe-over-alle-typene-i-Grep]], the [[List of all properties in Grep|engliste_properties]] and [[REST (json)|engREST-(json)]]. Each GREPF page has an English version at the bottom of the page, and the links below go straight to it.

- ✔️ [GREPF-2601B](GREPF‐2601B#english) (2025.06.24 (data/content)) Extend teaching level and subject type with new values for FOV
- ✔️ [GREPF-2596](GREPF‐2596#english) (2025.02.24) Bug: The status of competence aims and core elements is not set to expired in an expired LK20 curriculum
- ✔️ [GREPF-2475](GREPF‐2475#english) (2025.01.14) New watermarks/stamp on expired downloadable curricula + PDF/A
- ✔️ [GREPF-1983](GREPF‐1983#english) (2024.12.02) New final assessment, "modulvurdering" (module assessment, a boolean property on subject codes)
- ✔️ [GREPF-2316](GREPF‐2316#english) (2024.08.26) Phase out old APIs ~~( :warning: consultation deadline: 31.05.2024)~~
- ✔️ CONTENT (2024.06.34) Editorial content: [[Numerisk verdi for aarstrinn tatt i bruk]] (in Norwegian)
- ✔️ [GREPF-2372](GREPF‐2372#english) (2024.06.10) Endringer.html lacks LK20 updates
- ✔️ [GREPF-2317](GREPF‐2317#english) (2024.05.06) New assessment schemes for module-structured curricula
- ✔️ [GREPF-2361](GREPF‐2361#english) (2024.04.24) Bug: The type filter does not work on /endringer (/endringer?type=*)
- ✔️ [GREPF-2290](GREPF‐2290#english) (2024.04.15) Bug: Some types lack 'status' in the detailed view
- ✔️ [GREPF-2198](GREPF‐2198#english) (2024.01.07) Replaces/replaced-by links should not have validity ~~( :warning: consultation deadline: 24.11.2023)~~
- ✔️ [GREPF-2141](GREPF-2141#english) (2023.11.15) "laereplanstruktur" in KL06 (new attribute for curricula indicating whether a curriculum is [module-structured](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/wiki/Modulstrukturerte-læreplaner) or not)
- ✔️ [GREPF-2074](GREPF-2074#english) (2023.09.28) Link from expression of assessment to grade
- ✔️ [GREPF-2096](GREPF‐2096#english) (2023-09-04) "opprinnelige-planer" in KL06 (new reference between curricula for [module-structured curricula](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/wiki/Modulstrukturerte-læreplaner))
- ✔️ [GREPF-2041](GREPF‐2041#english) (2023-05-30) "hentet-fra" in KL06 (new reference between competence aims for [module-structured curricula](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/wiki/Modulstrukturerte-læreplaner))
- ✔️ [GREPF-2025](GREPF-2025#english) (2023-05-11) Sorting the order of programme area references in training subjects
- ✔️ [GREPF-1945](GREPF-1945#english) (2023-05-04) Typing of a number of objects that are not types today
- ✔️ [GREPF-1939](GREPF-1939#english) (2023-04-18) New link between subject codes: tilleggseksamen-ikke-normalt-loep (v201906 only)
- ✔️ [GREPF-1649](GREPF-1649#english) (2022-10-04) Mapping of competence aims between the old and new kompetansemaal_lk20 when a laereplan_lk20 is revised
- :x: ~~[[Mapping av læreplaninnhold mellom gammel og ny laereplan_lk20]]~~ (replaced by GREPF-1649 above)
- ✔️ [GREPF-1443](GREPF-1443#english) (2022-06-09) API for URI lookup
- ✔️ [GREPF-1441](GREPF-1441#english) (2022-06-09) URI lookup
- ✔️ [GREPF-1403](GREPF-1403#english) (2022-01-17) Previous names of education programmes, programme areas and notes (and possible later extensions/uses)
- ✔️ [GREPF-1250](GREPF-1250#english) (2021-10-06) Dump of json and json-ld

<br><br><br>
> * See also [[Versioning policy|engVersjoneringspolicy]] (with a list of available versions)<br>
