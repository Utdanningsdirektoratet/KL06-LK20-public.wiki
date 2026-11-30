# Velkommen til Grep (_"KL06 med både LK06 og LK20"_)
> For English, see [[Welcome to Grep|engHome]]

> <img align="left" width="150" src="https://raw.githubusercontent.com/wiki/Utdanningsdirektoratet/KL06-LK20-public/bilder/udir-logo_med_undertekst_w150.png">
> Denne wikien handler om Grep generelt, og Greps REST-API spesielt. Se også <a href="https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki">Greps SPARQL-tjeneste</a> .
>
> _Grep er den nasjonale databasen for fag, læreplaner og opplæringstilbud i grunnopplæringen. Alle fastsatte læreplaner i Kunnskapsløftet legges inn i Grep. I tillegg finnes kodeverk og informasjon om fag i grunnskole og videregående opplæring (vgo), inkludert vurderingsordninger, samt fag- og vitnemålsmerknader til bruk i dokumentasjon av opplæringen._
>
> _Grep er ikke et eget nettsted, men en database som nettjenester og andre kan hente data fra og presentere videre for sluttbrukere. Eksempler på dette er [direktoratets egne presentasjon av innholdet](https://www.udir.no/laring-og-trivsel/lareplanverket/), og [vilbli.no](https://www.vilbli.no), som er en ekstern tjeneste. På den måten er vi vår egen datakonsument på linje med hvem som helst av våre eksterne brukere._


## Kom i gang
1. **Skaff API-nøkkel.** Registrer deg i [portalen for API-håndtering](https://grep-apikeys.udir.no/), velg produktet «Ubegrenset tilgang» og opprett et abonnement. Abonnementet godkjennes manuelt av Grep-teamet, så du må regne med at det kan ta litt tid, særlig utenfor kontortid. Se [[API-nøkler]] for fremgangsmåte.
2. **Gjør et første kall.** Send nøkkelen i headeren `x-api-key`:
   ```
   curl -H "x-api-key: <din nøkkel>" https://data.udir.no/kl06/v201906/fagkoder/NOR1260
   ```
3. **Finn ut hva du fikk.** Svaret er et JSON-objekt. Se [[Liste over alle typene i Grep]] for å lese hva feltene betyr, og [[REST (json)]] for hvordan du lister og slår opp forekomster. Prøv gjerne kallene i [[Swagger]]. Se også [[Oppskrifter]] for ferdige eksempler (fagkode, gjeldende læreplan, kompetansemål, språk).

> Du kan også kalle APIet uten nøkkel, for eksempel mens du venter på godkjenning, men anonyme kall er strupet med *rate limiting* (ca. 100 kall per 60 sekunder) siden 1. oktober 2026. Med nøkkel slipper du dette.

## Hvilken vei skal jeg velge?
Alle veiene gir de samme dataene. Velg etter hva du skal gjøre:

| Du vil … | Bruk | Start her |
|---|---|---|
| bygge en nettjeneste eller app som henter læreplaner og kodeverk | **REST (json)** | [[REST (json)]] |
| laste hele datasettet til din egen database | **Dump** (zip, oppdatert hver natt) | [[Dump]] |
| stille spørsmål på tvers av data og finne sammenhenger (semantisk graf-søk) | **RDF/SPARQL** | [Greps SPARQL-tjeneste](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste) |

Dokumentasjonen ligger i to GitHub-wikier: **denne** handler om det vanlige APIet (REST), og **[SPARQL-wikien](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki)** handler om de samme dataene som RDF. Kommer du fra SPARQL-wikien og vil se hvordan en egenskap heter i JSON, finner du det i [[Typer og egenskaper i Grep; REST vs SPARQL]].

Du er også velkommen til å bruke [den åpne Slack-kanalen vår](https://join.slack.com/t/data-udir-no-kl06/shared_invite/zt-4gyicqzjm-exGfMhF0R7P5gZg1zvn8wA) for å følge med på varslinger og stille spørsmål. Du kan også skrive til [teknisk.grep@udir.no](mailto:teknisk.grep@udir.no).

## Lisens og vilkår
Dataene i Grep er åpne og kan brukes fritt, også kommersielt, under [Norsk lisens for offentlige data (NLOD)](https://data.norge.no/nlod/no). Oppgi Utdanningsdirektoratet som kilde, for eksempel slik: «Inneholder data under NLOD, tilgjengeliggjort på data.udir.no». Se [vilkår for bruk](https://www.udir.no/om-udir/data/vilkar-for-bruk/) for detaljer, blant annet at Udirs logo ikke skal brukes uten særskilt avtale.

## Hva inneholder Grep?
[<img align="left" width="300" src="https://raw.githubusercontent.com/wiki/Utdanningsdirektoratet/KL06-LK20-public/bilder/grep_som_grafer_l_trsp.png">](../wiki/Grafer-om-Grep)
Grep består i hovedsak av to hoveddeler.

1. Læreplansfæren <br>Den første kan vi kalle "læreplansfæren", altså alt som har med læreplanene i LK06 og LK20 å gjøre, og innholdet i dem, slik som kompetansemålsett og kompetansemål. 

2. Den administrative sfæren<br>Den andre delen består av administrative data, slik som fagkoder (med flere som typisk har med vurdering og vitnemål og annen dokumentasjon å gjøre), årstrinn og tilbudsstruktur med utdanningsprogram og underliggende programområder.

I artikkelen [[Grafer om Grep]] vil du få se en litt mer detaljert modell som beskriver innholdet i Grep, og lese om hvordan disse delene henger sammen, slik at det forhåpentligvis blir lettere å sette i gang med å bruke data fra Grep.

## Gjeldende versjon av Grep: v201906
<img  align="left" width="100" src="https://raw.githubusercontent.com/wiki/Utdanningsdirektoratet/KL06-LK20-public/bilder/kontinuerlig_arbeid_hv_bg.png" /> Vi jobber kontinuerlig med videreutvikling og å forbedre Grep. Den gjeldende versjonen inkluderer både de gamle læreplanene i LK06 og de nye som kom med LK20 (også kalt fagfornyelsen), samt øvrig kodeverk for både LK06 og LK20.

Husk at versjoner av Grep ikke må forveksles med versjoner av innholdselementer, f.eks. versjoner av de ulike læreplanene.

> Se også:
> * [[Versjoneringspolicy]] (med liste over tilgjengelige versjoner)<br>
> * [[KL06, LK06 og LK20 – hva er greia???|KL06, LK06 og LK20 – hva er greia]]

## Videre lesing
- [[Liste over alle typene i Grep]]: alle klassene/typene i datamodellen, med beskrivelse
- [[Grafer om Grep]]: hvordan delene henger sammen
- [[Ordliste]]: begrepene vi bruker (norsk og engelsk side om side)
- [[Ofte stilte spørsmål]]
- [[Mer i dybden]]: utvalgte temaer