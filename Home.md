# Velkommen til Grep (_"KL06 med både LK06 og LK20"_)
> <img align="left" width="150" src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/udir-logo_med_undertekst_w150.png">
> Denne wikien handler om Grep generelt, og Greps REST-API spesielt. Se også <a href="https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki">Greps SPARQL-tjeneste</a> .
>
> _Grep er den nasjonale databasen for fag, læreplaner og opplæringstilbud i grunnopplæringen. Alle fastsatte læreplaner i Kunnskapsløftet legges inn i Grep. I tillegg finnes kodeverk og informasjon om fag i grunnskole og videregående opplæring (vgo), inkludert vurderingsordninger, samt fag- og vitnemålsmerknader til bruk i dokumentasjon av opplæringen._
>
> _Grep er ikke et eget nettsted, men en database som nettjenester og andre kan hente data fra og presentere videre for sluttbrukere. Eksempler på dette er [direktoratets egne presentasjon av innholdet](https://www.udir.no/laring-og-trivsel/lareplanverket/), og [vilbli.no](https://www.vilbli.no), som er en ekstern tjeneste. På den måten er vi vår egen datakonsument på linje med hvem som helst av våre eksterne brukere._


## Dokumentasjonen er fordelt på to github-wikier
- **[Denne]()** som handler om det vi ofte refererer til som "det vanlige APIet"
- **[SPARQL](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki)** som handler om de samme dataene som i REST, men her som RDF/SPARQL (semantisk graf-søk).

Vi har valgt å skille disse to siden de representerer to ganske forskjellige måter å behandle dataene på.

I tillegg er du velkommen til å bruke [den åpne Slack-kanalen vår](https://join.slack.com/t/data-udir-no-kl06/shared_invite/zt-6i746mfa-9UZ66SuquKrFYEvWvK~0Eg). Her kan du følge med på varslinger, samt stille spørsmål.

## Hva inneholder Grep?
[<img align="left" width="300" src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/grep_som_grafer_l_trsp.png">](../wiki/Grafer-om-Grep)
Grep består i hovedsak av to hoveddeler.

1. Læreplansfæren <br>Den første kan vi kalle "læreplansfæren", altså alt som har med læreplanene i LK06 og LK20 å gjøre, og innholdet i dem, slik som kompetansemålsett og kompetansemål. 

2. Den administrative sfæren<br>Den andre delen består av administrative data, slik som fagkoder (med flere som typisk har med vurdering og vitnemål og annen dokumentasjon å gjøre), årstrinn og tilbudsstruktur med utdanningsprogram og underliggende programområder.

I artikkelen [[Grafer om Grep]] vil du få se en litt mer detaljert modell som beskriver innholdet i Grep, og lese om hvordan disse delene henger sammen, slik at det forhåpentligvis blir lettere å sette i gang med å bruke data fra Grep.

## Gjeldende versjon av Grep: v201906
<img  align="left" width="100" src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/kontinuerlig_arbeid_hv_bg.png" /> Vi jobber kontinuerlig med videreutvikling og å forbedre Grep. Den gjeldende versjonen inkluderer både de gamle læreplanene i LK06 og de nye som kom med LK20 (også kalt fagfornyelsen), samt øvrig kodeverk for både LK06 og LK20. For den forrige versjonen som kun har LK06-innhold, se [dokumentasjonen om v201802](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/wiki/Om-forrige-versjon-(v201802)).

Husk at versjoner av Grep ikke må forveksles med versjoner av innholdselementer, f.eks. versjoner av de ulike læreplanene.

> Se også:
> * [[Versjoneringspolicy]] (med liste over tilgjengelige versjoner)<br>
> * [[KL06, LK06 og LK20 – hva er greia???]]

## Et bra sted å starte
Et bra sted å starte, er å skaffe seg oversikt over alle klassene/typene i Greps datamodell, og beskrivelse av disse. Dette finner du på siden [[Liste over alle typene i Grep]].