> For English, see [[Further development|engVidereutvikling]]

Vi jobber kontinuerlig med å videreutvikle Grep. Mye av det vi gjør er ikke direkte synlig for datakonsumentene, og handler om drift og effektivisering, samt bakenforliggende systemer for læreplanutvikling og administrasjon av øvrig kodeverk. Det skriver vi ikke så mye om her. Nedenfor lister vi opp det som kommer mer direkte til nytte for datakonsumentene våre.

> Se også videreutvikling av [RDF/SPARQL-grensesninttet](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Videreutvikling)
>
> Vil du heller lese om det som er ferdig og nytt, formulert som korte artikler? Se [[Hva er nytt i Grep]].

<!-- 
- ✔️
- 📅
-->

# Dette jobber vi med:
## Større epics
- ✔️ [[API-nøkler]] for REST-API-et vårt: lansert 1. juni 2026, og håndhevet fra 1. oktober 2026 (anonyme kall er begrenset med rate limiting)
- ✔️ SPARQL-endepunktene våre gikk over til Apache Jena Fuseki 9. november 2026 (tidligere GraphDB). Se [RDF/SPARQL-wikien](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki)
- ✔️ [[Modulstrukturerte læreplaner]] (i samarbeid med HK-dir)
- 📅 Ontologi/Terminologi med definisjoner (under utprøving, [se artilkkel i SPARQL-wikien vår](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Ontologi-for-Grep). Det er også mulig vi også går for [SKOS](https://data.norge.no/specification/skos-ap-no-begrep/))

## Diverse
- 🧠 [[grepGPT]]: Vi tester ut en egen GPT for Grep-data

## Endringslogg
> _"GREPF-nnnn"_ nedenfor kan ses på som "vår referanse"<br>
> Fallende sortering

> Sidene bak hver GREPF-referanse er **datert historikk**. De beskriver hva som ble besluttet og hvordan det ble løst da saken ble prodsatt, og er ikke oppdatert til dagens tilstand. For gjeldende dokumentasjon, se [[Liste over alle typene i Grep]], [[Liste over properties/egenskaper i Grep|liste_properties]] og [[REST (json)]].

- ✔️ [[GREPF‐2601B]] (2025.06.24 (data/innhold)) Utvide opplæringsnivå og fagtype med nye verdier for FOV
- ✔️ [[GREPF‐2596]] (2025.02.24) Bug: Status på kompetansemål og kjerneelementer settes ikke til utgått i utgått LK20-plan
- ✔️ [[GREPF‐2475]] (2025.01.14) Nye vannmerker/stempel på utgåtte nedlastbare læreplaner + PDF/A
- ✔️ [[GREPF‐1983]] (2024.12.02) Ny sluttvurdering, "modulvurdering" (boolsk egenskap på fagkode)
- ✔️ [[GREPF‐2316]] (2024.08.26) Fase ut gamle API ~~( :warning: høringsfrist: 31.05.2024)~~
- ✔️ INNHOLD (2024.06.34) Redaksjonelt innhold: [[Numerisk verdi for aarstrinn tatt i bruk]]
- ✔️ [[GREPF‐2372]] (2024.06.10) Endringer.html mangler LK20-oppdateringer
- ✔️ [[GREPF‐2317]] (2024.05.06) Nye vurderingsordninger for modulstrukturerte læreplaner
- ✔️ [[GREPF‐2361]] (2024.04.24) Bug: Type-filter fungerer ikke på /endringer (/endringer?type=*)
- ✔️ [[GREPF‐2290]] (2024.04.15) Bug: Enkelte typer mangler 'status' i detaljvisning
- ✔️ [[GREPF‐2198]] (2024.01.07) Erstatter/erstattes-av-koblinger skal ikke ha gyldighet ~~( :warning:høringsfrist: 24.11.2023)~~
- ✔️ [[GREPF-2141]] (2023.11.15) "laereplanstruktur" i KL06 (nytt attributt for læreplaner for å angi om en læreplan er [modulstrukturert](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/wiki/Modulstrukturerte-læreplaner)) eller ikke
- ✔️ [[GREPF-2074]] (2023.09.28) Kobling, vurderingsuttrykk mot karakter
- ✔️ [[GREPF‐2096]] (2023-09-04) "opprinnelige-planer" i KL06 (ny referanse mellom læreplaner for [modulstrukturerte læreplaner](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/wiki/Modulstrukturerte-læreplaner))
- ✔️ [[GREPF‐2041]] (2023-05-30) "hentet-fra" i KL06 (ny referanse mellom kompetansemål for [modulstrukturerte læreplaner](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/wiki/Modulstrukturerte-læreplaner))
- ✔️ [[GREPF-2025]] (2023-05-11) Sortering av rekkefølge på programområde-referanse i opplæringsfag
- ✔️ [[GREPF-1945]] (2023-05-04) Typing av en rekke objekter som ikke er typer i dag
- ✔️ [[GREPF-1939]] (2023-04-18) Ny kobling mellom fagkoder: tilleggseksamen-ikke-normalt-loep (kun v201906)
- ✔️ [[GREPF-1649]] (2022-10-04) Mapping av kompetansemål mellom gammelt og nytt kompetansemaal_lk20 ved revidering av laereplan_lk20
- :x: ~~[[Mapping av læreplaninnhold mellom gammel og ny laereplan_lk20]]~~ (erstattet av GREPF-1649 over)
- ✔️ [[GREPF-1443]] (2022-06-09) API for URI-oppslag
- ✔️ [[GREPF-1441]] (2022-06-09) URI-oppslag
- ✔️ [[GREPF-1403]] (2022-01-17) Tidligere navn på utdanningsprogram, programområder og merknader (og evt. senere utvidelser/anvendelser)
- ✔️ [[GREPF-1250]] (2021-10-06) Dump av json og json-ld

<!-- 📅 -->
<br><br><br>
> * Se også [[Versjoneringspolicy]] (med liste over tilgjengelige versjoner)<br>