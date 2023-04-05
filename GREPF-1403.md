Denne siden er en del av [[Videreutvikling]]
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
