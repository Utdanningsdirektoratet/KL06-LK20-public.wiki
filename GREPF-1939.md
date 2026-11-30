> Denne siden er en del av [[videreutvikling]]<br>
> For English, see [the English version below](#english)<br>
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

<br>

---
<a name="english"></a>
> **English version.** This page is part of [[Further development|engVidereutvikling]]<br>

> For the SPARQL version of this case, see [our SPARQL wiki](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/GREPF-1939) (in Norwegian)<br>

GREPF-1939 (2023-04-18):<br>

# New link between subject codes in KL06 (v201906)
## Background
For the trade and journeyman's certificate examination, an additional examination is required for everyone who has not followed the ordinary course of study. This is common, and the examination usually belongs to the same curriculum as the trade and journeyman's certificate examination, and shows up fine in lists of subject codes linked to the curriculum for vg3.
**But:** deviating subjects (the electrical trades, the gunsmith trade, possibly a few more) already have an extra examination at vg3 level for everyone. For these subjects the additional examination is to be at vg2 level (based on the vg2 curriculum). These codes are not shown automatically on the page for the vg3 curriculum, and we have no good enough relations or mechanisms to handle this without messing up something else. So: time to handle these additional examinations with their own logic/link. We have chosen to use the classification as a deviating subject to know that we must then bring up the additional examination and show it too. (Exceptional case.)

## Solution description
Official long name: "tilleggseksamen for alle som ikke har fulgt normalt opplæringsløp" (additional examination for everyone who has not followed the normal course of study; verbatim from the assessment chapter).
Name in the data: `tilleggseksamen-ikke-normalt-loep`

### What we do in the background
The Grep client is set up for a new type of link between subject codes (one to many). It must be possible to add a validity period to the link, and the link must be updatable.

### Solution description
In KL06/v201906 a new link array is added for subject codes.
The links entered via the client are listed like other similar subject code links (bygger-paa, benyttes-sammen-med).
The links can include validity.
The change is only made in v201906. (201604 and 201802 do not get this change.)

## Acceptance criteria KL06
### AC 1 - new field on subject code
As a consumer of subject codes in kl06/v201906<br>When I open the detail file for a specific subject code<br>Then I should see a new field tilleggseksamen-ikke-normalt-loep

### AC 2 - one or more links to an additional examination
As a consumer of subject codes in kl06/v201906
When I open a detail file for a subject code that is linked to one or more additional examinations in the code set
Then I should see
<ol type="a">
  <li>that the field tilleggseksamen-ikke-normalt-loep is an array</li>
  <li>that the array contains references to each additional examination for the subject code</li>
  <li>that each reference is to another subject code</li>
  <li>that the references contain id, kode, tittel, grep-type, URI, URL-data, gyldighet (gyldig-fra, gyldig-til - both may be null) and status</li>
</ol>

### AC 3 - no links
As a consumer of subject codes in kl06/v201906<br>When I open a detail file for a subject code that is not linked to an additional examination in the code set<br>Then I should see that the field tilleggseksamen-ikke-normalt-loep is an empty array

### AC 4 - no change in old versions
As a consumer of subject codes in kl06/v201604 or v201802<br>When I open a detail file for a subject code<br>Then I should not see a new field `tilleggseksamen-ikke-normalt-loep`
