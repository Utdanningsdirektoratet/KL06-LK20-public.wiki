> For English, see [[What's new in Grep?|engHva-er-nytt-i-Grep]]

# Hva er nytt i Grep?
Her forteller vi om det som er nytt i Grep og som er ferdig, med den nyeste endringen først. Det vi jobber med framover finner du under [[Videreutvikling]], og detaljene for hver sak ligger på sidene som er lenket under.

**Vil du følge med på endringer i selve dataene** (nye eller endrede fagkoder, læreplaner osv.)? Se oppskriften [Følg med på endringer i dataene](Oppskrifter#7-følg-med-på-endringer-i-dataene). Varsler om tekniske endringer sendes også i Slack-kanalen `#varslinger` ([[Ta kontakt med oss]]).

## 2026
**API-nøkler for REST-APIet.** Nøkler ble lansert 1. juni 2026, og fra 1. oktober 2026 håndheves de: anonyme kall begrenses med rate limiting. Se [[API-nøkler]] og [[Feilsøking]].

**SPARQL-endepunktene har gått over til Apache Jena Fuseki** (9. november 2026, tidligere GraphDB). Se [SPARQL-wikien](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki).

## 2025
**Forberedende opplæring for voksne (FOV) kan nå identifiseres direkte** (juni 2025). Det er nye verdier for fagtype (`fagtype_fov`, kortform «FV») og opplæringsnivå (`opplaeringsnivaa_fov`). Før måtte du kombinere fagtypen `fagtype_grunnskolefag` med merkelappen `for_voksenopplaering`. Merkelappene er beholdt. Se [[GREPF‐2601B]].

**Utgåtte LK20-planer: kompetansemål og kjerneelementer får status «utgått»** (februar 2025). Tidligere sto de ofte som «publisert» selv om læreplanen de tilhørte var utgått. Se [[GREPF‐2596]].

**Utgåtte læreplaner har vannmerke og stempel, og PDF/A er tilgjengelig** (januar 2025). Nedlastbare læreplaner er harmonert mellom LK06 og LK20, og du kan bruke filendelsen `.pdfa` for PDF/A (uten stempel og vannmerke, til langtidslagring). Se [[GREPF‐2475]].

**Ny sluttvurdering: «modulvurdering»** (desember 2024). En ny boolsk egenskap, `modulvurdering`, under vurderingsordning på fagkoder, for vurdering av moduler i forberedende opplæring for voksne. Se [[GREPF‐1983]].

## 2024
**Gamle API-versjoner er fjernet** (26. august 2024). Bare v201906 er tilgjengelig. Se [[GREPF‐2316]] og [[Versjoneringspolicy]].

**Endringsfeeden (`/endringer`) dekker nå LK20** (juni 2024). Du kan filtrere på LK20-typer, for eksempel `type=laereplan_lk20`. Se [[GREPF‐2372]] og [[GREPF‐2361]], og oppskriften [Følg med på endringer i dataene](Oppskrifter#7-følg-med-på-endringer-i-dataene).

**Nye vurderingsordninger for modulstrukturerte læreplaner** (mai 2024): «Modulvurdering» og «Eksamen for deltakere». Se [[GREPF‐2317]] og [[Modulstrukturerte læreplaner]].

**Flere oppslagstyper har fått «status» i detaljvisning** (april 2024). Tidligere manglet 16 oppslagstyper (blant annet eksamensordning, karakter og vurderingsuttrykk) status i detaljvisning. Se [[GREPF‐2290]].

**Erstatter/erstattes-av har ikke lenger gyldighetsdatoer** (januar 2024). Datoene i gyldighetsobjektet under `erstatter` og `erstattes-av` på LK20-læreplaner er fjernet, siden de var datoene til det refererte objektet og ikke koblingen. Se [[GREPF‐2198]].

## 2023
**Modulstrukturerte læreplaner kan gjenkjennes i dataene.** Det kom flere nye egenskaper:
- `laereplanstruktur` på LK20-planer forteller om en plan er modulstrukturert eller ikke (november 2023, [[GREPF-2141]])
- `opprinnelige-planer` viser hvilke planer en modulstrukturert plan er laget ut fra (september 2023, [[GREPF‐2096]])
- `hentet-fra` på kompetansemål viser hvilket kompetansemål det er kopiert fra (mai 2023, [[GREPF‐2041]])

Se også [[Modulstrukturerte læreplaner]] og [[Modulstrukturerte læreplaner for voksne]].

**Vurderingsuttrykk kobles til karakterer.** Egenskapen `tillatte-uttrykk` viser hvilke karakterer et vurderingsuttrykk kan brukes med (september 2023). Se [[GREPF-2074]].

**Hjelpeobjekter er blitt egne typer** (mai 2023). Objekter som tidligere bare fantes inne i andre objekter har fått typer og URI-oppslag. Se [[GREPF-1945]].

**Tilleggseksamen for avviksfag** (april 2023). Ny kobling mellom fagkoder for tilleggseksamen som ikke tilhører normalt løp, for eksempel i elektrofagene. Se [[GREPF-1939]].

## 2022
**Gjenbruk av kompetansemål ved revisjon.** `gjenbruk-av` på kompetansemål i en revidert LK20-plan peker til kompetansemålet i forrige revisjon, siden kodene ikke lenger gjenbrukes (oktober 2022). Se [[GREPF-1649]] og [[property_gjenbruk-av]].

**URI-oppslag** (våren 2022). `uri` på alle elementer kan nå slås opp: en nettleser får en side om elementet, og legger du til `.json` (eller sender `Accept: application/json`) får du JSON. Se [[URI-oppslag]] og [[API for URI-oppslag|API-for-URI-oppslag]].

**Tidligere navn** (januar 2022). Du kan slå opp tidligere navn på utdanningsprogram, programområder og merknader som har endret navn, men beholdt koden. Se [[GREPF-1403]] og [[Tidligere navn på utdanningsprogram, programområder og merknader|Tidligere-navn-på-utdanningsprogram,-programområder-og-merknader-(og-evt.-senere-utvidelser]].

## 2021
**Dump av hele Grep** (oktober 2021). Hele datasettet kan lastes ned som zip, i JSON eller JSON-LD. Se [[Dump]] og [[GREPF-1250]].

---
*Eldre og mer teknisk oversikt, med alle saksnumrene: [[Videreutvikling]]. Overgangen fra v201802 til v201906 (2019) er beskrevet i den arkiverte siden [[Hva er nytt med v201906]].*
