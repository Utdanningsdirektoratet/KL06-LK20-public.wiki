# Grep – en sniktitt under panseret
Du som datakonsument av Grep, ser bare den delen av Grep som er beskrevet som API og SPARQL-endepunkt. Produksjonen av disse dataene skjer via flere systemer som til slutt sørger for at dette blir publisert, åpent tilgjengelig for alle.

## Fire systemer
I grove trekk består Grep av fire systemer:
* Læreplanutvikleren (LPU)
* Grepadmin
* Den gamle Grep-klienten
* API og andre grenseflater mot interne og eksterne datakonsumenter (se "Output" i modellen under)<br>

![Illustrasjon som viser hva Grep består av og hvordan det henger sammen](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/grep_under_panseret.png)

## Felles kodeverk
Det hele startet i 2004 da det ble besluttet at flere kodeverket skulle samles til ett og samme system for større helhet og sammenheng. Dette gjalt:
* fagkoder
* kodeverk for tilbudsstrukturen (utdanningsprogram med underliggende programområder)
* deler av fag- og timefordelingen
* læreplanene for grunnopplæringen

Målet var at alt dette skulle utgjøre et felles nasjonalt kodeverk som kunne være én autorativ kilde for de områdene som representeres av kulepunktene over.

I 2005 fikk vi den første utgaven av det vi kaller Grep-klienten som ble brukt til å opprette og forvalte dataene som utgjør Grep. Vi var nå klare for å kunne publisere de nye læreplanene i Kunnskapsløftet (LK06) som skulle gjelde fra høsten 2006. I starten var det slik at vi mottok Word-filer fra læreplangruppeene med de læreplanene som skulle publiseres. Disse ble så punshet, eller rettere – "for hånd" klipt og limt inn i Grep-klienten. Vi måtte leie inn en god bunke studenter for å kunne rekke dette før den første lanseringen.<br>
![Skjermdump av den gamle Grep-klienten](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/grepklient2.png)

Hvis vi gjør et langt hopp til arbeidet med Kunnskapsløtet LK20, Fagfornyelsen i 2020, så sørget vi denne gangen for å utvikle det vi kaller Læreplanutvikleren (forkortet LPU), slik at læreplangruppene selv kunne legge dette rett inn i Grep. På det mest hektiske, besto brukermassen til Læreplanutvikleren av over 1000 brukere. 

Da vi utviklet LPU, sørget vi for at læreplanforfatterne selv kunne for eksempel lage koblinger mellom kompetansemål og de andre delene av læreplanen (Grunnleggende ferdigheter, tverrfaglige temaer og fagenes kjerneelementer). I tillegg sørget vi for at de kunne koble kompetansemål til hverandre for å uttrykke progresjon (mellom kompetansemålsett). Se illustrasjonen nedenfor.<br>
![Skjermdump av LPU](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/lpu.png)

Med dette mener vi at vi nå har gått et betydelig skritt fra digitisering i retning digitalisering.

Videre – for at innholdet i LPU skal kunne publiseres, er Grepadmin verktøyet vi pruker for å koble læreplaninnhold mot det øvrige kodeverket. I eksempelet nedenfor, viser vi hvordan en administrator kan legge inn om læreplanen kan oversettes til hvilke tilgjengelige språk (hvis haket av, vil LPU bli utstyrt med oversetteslesmodul for den aktuelle læreplanen, samt at man kan gå inn på de språkene som er haket av og utføre selve oversettingen). LPU har også en egen brukergruppe for oversettere.<br>
![Skjemdump av Grepadmin](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/grepadmin.png)



## Litt mer om Grep-komponentene
Vi gjentar den første illustrasjonen over:
![Illustrasjon som viser hva Grep består av og hvordan det henger sammen](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/grep_under_panseret.png)
#### 01 Input:  Læreplanutvikleren (LPU)
Læreplangrupper (over 1000 eksterne brukere) og interne fagansvarlige (ca 50) + admin som 
* oppretter og skriver læreplaner (prosa) og kobler elementer sammen for digital visning og søk
* eget oversettelsesgrensesnitt

#### 02 Input: Grepadmin
Verktøy for å administrere læreplaner (LK20),
* knytte disse til øvrig kodeverk og tilbudsstruktur
* administrasjon av metadata og faste overskrifter

Grepadmin skal på sikt overta for den gamle Grepklienten, slik at denne fases ut. Unntaket er LK06-innhold. Da vil nok de gamle læreplanene (LK06) stå uten noen redigeringsgrensesnitt, men dataene vil fortsatt være tilgjengelig (eventuelle endringer må da foretas rett i databasen).

#### 03 Input: Gammel Grepklient (internt kalt Grep3)
Verktøy for å opprette og administrere læreplaner (LK06),
* knytte disse til øvrig kodeverk og tilbudsstruktur
* administrasjon av metadata og faste overskrifter
* opprette og forvalte fagkoder og kodeverk for tilbudsstruktur (for både LK06 og LK20)

#### Output (KL06)
Outputen er APIet i navnerommet https://data.udir.no/kl06. Dette er beskrevet på siden [[API]] som lenker videre til informasjon om 
* REST (json) og
* Swagger (201906)

Så har vi i tillegg et RDF-endepunkt med graf-søk som er tilgjengelig på https://sparql-data.udir.no.
Måten denne er bygget på, er at vi har laget et script som hver natt litt forenklet sagt oversetter dagens versjon av json til jsonld som deretter hver natt tankes til graf-databasen. Gårsdagens data slettes, og erstattes så med dagens jsonld-dump.

> _Apropos dump: Se også [[Dump]]. Det er jsonld-versjonen av denne som sendes rett til graf-databasen hver natt._



## Menneskelige ressurser i Grep
Den viktigste Grep-komponenten er likevel det vi kaller Grep-teamet. De av oss i teamet om jobber internt i Utdanningsdirektoratet består til daglig av 2,5 årsverk på systemforvaltersiden (Divisjon for kunnskap og teknologi), og 1,5 ressurser på systemeiersiden (Divisjon for læring og vurdering). I tillegg har vi (for tiden) 3 årsverk med eksterne utviklere.

Men det er likevel flere mennesker som er involvert i Grep. For eksempel er det et eget læreplanforvaltningsteam som bruker LPU og (i noen grad) Grepadmin i sitt arbeid med å forvalte og utvikle læreplanene. Ved større reformer/revisjoner av læreplaner (slik som LK06 og LK20), involveres også eksterne som rekrutteres i de forskjellige læreplangruppene. Det er de som vi gjerne kaller læreplanforfattere.