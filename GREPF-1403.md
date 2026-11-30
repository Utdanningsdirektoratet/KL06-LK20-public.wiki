Denne siden er en del av [[Videreutvikling]]
> For English, see [the English version below](#english)<br>
> <strong>Vår referanse:</strong> GREPF-1403<br>
> <strong>Status:</strong> Satt i produksjon 17.01.2022<br

# Tidligere navn på utdanningsprogram, programområder og merknader 
(og evt. senere utvidelser/anvendelser)
## Brukerhistorie
Som ekstern bruker ønsker jeg å kunne slå opp i tidligere navn på elementer i Grep for å gjenfinne utdanningsprogram, programområder og merknader (fag- og vitnemålsmerknader) som har endret navn, men har beholdt kode.

## Løsningsbeskrivelse
### Oppslag på enkeltelement
Ny elementtype i KL06: ```tidligere_navn``` (grep-type), kode: ```tidligere_navn_<løpenummer>```<br>
**Attributter:**<br>
- id
- kode
- uri
- url-data
- tittel (språkversjonert)
- grep-type
- status
- sist-endret
- tidligere-navn-for" (referanse til aktuelt element)
    - kode (koden til elementet det refereres til)
    - uri
    - url-data
    - tittel (språkversjonert)
    - gyldighet
        - gyldig-fra
        - gyldig-til
    - id
    - grep-type
    - status

### Liste over elementer
Gitt at jeg slår opp i KL06 på historiske navn via ```https://data.udir.no/kl06/<versjon>/tidligere-navn/```<br>
Så skal jeg kunne
1. Se en liste over fullstendige elementer på historiske navn på utdanningsprogram, programområder og merknader (og evt. senere utvidelser/anvendelser)
2. Se at listen er sortert etter kode

<br>

---
<a name="english"></a>
> **English version.** This page is part of [[Further development|engVidereutvikling]]<br>

> <strong>Our reference:</strong> GREPF-1403<br>
> <strong>Status:</strong> Put into production 17.01.2022<br>

# Previous names of education programmes, programme areas and notes
(and possible later extensions/uses)
## User story
As an external user, I want to be able to look up previous names of elements in Grep, to find education programmes, programme areas and notes (subject and diploma notes) that have changed their name but kept their code.

## Solution description
### Lookup of a single element
New element type in KL06: ```tidligere_navn``` (grep-type), code: ```tidligere_navn_<serial number>```<br>
**Attributes:**<br>
- id
- kode
- uri
- url-data
- tittel (language-versioned)
- grep-type
- status
- sist-endret
- tidligere-navn-for (reference to the element in question)
    - kode (the code of the element referred to)
    - uri
    - url-data
    - tittel (language-versioned)
    - gyldighet
        - gyldig-fra
        - gyldig-til
    - id
    - grep-type
    - status

### List of elements
Given that I look up historical names in KL06 via ```https://data.udir.no/kl06/<version>/tidligere-navn/```<br>
Then I should be able to
1. See a list of complete elements for historical names of education programmes, programme areas and notes (and possible later extensions/uses)
2. See that the list is sorted by code
