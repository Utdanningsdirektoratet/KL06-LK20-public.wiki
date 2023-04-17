> Denne siden er en del av [[videreutvikling]]<br>
> For SPARQL-versjon av denne saken, se [SPARQL-wikien vår](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/GREPF-1939)<br>

---
GREPF-1939 (2023-04-18):<br>

# Ny kobling mellom fagkoder i KL06 (v201906)
## Bakgrunn
For fag- og svenneprøven avkreves det en tilleggseksamen for alle som ikke har fulgt ordinært løp. Dette er vanlig, og eksamenen tilhører som regel samme læreplan som fag- og svenneprøven, og kommer fint opp i lister over fagkoder tilknyttet læreplanen for vg3.
**Men:** avviksfag (elektrofagene, børsmakerfag, muligens noen til) har allerede en ekstra eksamen på vg3-nivå for alle. For disse fagene skal tilleggseksamenen være på vg2-nivå (basert på vg2-planen). Disse kodene vises ikke automatisk på siden for vg3-planen, og vi har ingen gode nok sammenhenger eller mekanismer til å håndtere dette uten å rote til noe annet. Så: på tide å takle disse tilleggseksamenene med egen logikk/kobling. Da har vi valgt å benytte klassifiseringen som avviksfag til å vite at vi da må hente frem tilleggseksamen og vise denne også. (Unntakstilfelle).

## Løsningsbeskrivelse
Offisielt langt navn: "tilleggseksamen for alle som ikke har fulgt normalt opplæringsløp" (ordrett fra vurderingskapittelet).
Navn i datagrunnlaget: `tilleggseksamen-ikke-normalt-loep`

### Hva vi gjør i bakgrunnen
I Grep-klienten legges det til rette for en ny type kobling mellom fagkoder (en til mange). Det skal være mulig å legge til gyldighetsperiode på koblingen, og koblingen skal kunne oppdateres.

### Løsningsbeskrivelse
I KL06/v201906 legges det til en ny koblingsarray for fagkoder.
Koblingene lagt inn via klienten skal listes som andre tilsvarende fagkodekoblinger (bygger-paa, benyttes-sammen-med).
Koblingene vil ha mulighet for å ha med gyldighet.
Endringen skal kun gjøres i v201906. (201604 og 201802 skal ikke få denne endringen).

## Akseptansekrav KL06
### AK.1 - nytt felt på fagkode
Som konsument av fagkoder i kl06/v201906<br>Når jeg åpner detaljfilen for en spesifikk fagkode<br>Så skal jeg se et nytt felt tilleggseksamen-ikke-normalt-loep

### AK.2 - en eller flere koblinger til tilleggseksamen
Som konsument av fagkoder i kl06/v201906
Når jeg åpner en detaljfil for en fagkode som er koblet mot en eller flere tilleggseksamen i kodeverket
Så skal jeg se
<ol type="a">
  <li>at feltet tilleggseksamen-ikke-normalt-loep er et array</li>
  <li>at arrayet inneholder referanser til hver tilleggseksamen for fagkoden</li>
  <li>at hver referanse er til en annen fagkode</li>
  <li>at referansene inneholder id, kode, tittel, grep-type, URI, URL-data, gyldighet (gyldig-fra, gyldig-til - begge kan være null) og status</li>
</ol>

### AK.3 - ingen koblinger
Som konsument av fagkoder i kl06/v201906<br>Når jeg åpner en detaljfil for en fagkode som ikke er koblet mot tilleggseksamen i kodeverket<br>Så skal jeg se at feltet tilleggseksamen-ikke-normalt-loep er et tomt array

### AK.4 - ingen endring i gamle versjoner
Som konsument av fagkoder i kl06/v201604 eller v201802<br>Når jeg åpner en detaljfil for en fagkode<br>Så skal jeg ikke se et nytt felt `tilleggseksamen-ikke-normalt-loep`