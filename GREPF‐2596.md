> Denne siden er en del av [[videreutvikling]]<br>
> For English, see [the English version below](#english)<br>

---
Vår referanse: GREPF-2596, release-dato: ASAP (#fixmefirst)

# GREPF-2596 – Bug: Status på kompetansemål og kjerneelementer settes ikke til utgått i utgått LK20-plan

## Bakgrunn
Vi har nå fått en melding fra en av våre datakonsumenter om at det finnes mange kompetansemål og kjerneelementer som nå står som publisert, men som tilhører utgått læreplan. 

Dette gjelder kun LK20, siden vi hadde mange av de som ble revidert nå rundt jul, og vi ikke har så mye erfaring med å sette disse utgått tidligere. I LK06 hadde vi fenomenet gjenbruk av kompetansemål på tvers av læreplaner og revisjoner.

Mer detaljert: Vi har sjekket litt via SPARQL og funnet at vi har 21 utgåtte LK20-læreplaner, og alle 965 tilhørende kompetansemål har status publisert. Det samme gjelder 86 kjerneelementer.

Oppgaven som utviklerne våre har fått er todelt, siden dette både handler om kompetansemål og kjerneelementer og deres forhold til tilhørende læreplans status "utgått". Da skal vi altså løpe igjennom alle _kompetansemaal_lk20_ og _kjerneelement_lk20_ som har "tilhoerer-laereplan" med status "utgaatt", og i tankingen ut mot APIet sette til utgått disse kompetansemålene og kjerneelementene.

## Testing
### Test-regime 1: Sjekke alle de berørte elementene
Den enkleste måten å teste alle elementene på, er å kjøre to SPARQL-spørringer, én for kompetansemål, og én for kjerneelementer. Kjør følgende spørring i det miljøet du skal teste i (her har vi [Beta](https://sparql-beta-data.udir.no/sparql) og [Prod](https://sparql-data.udir.no/sparql)):
``` SPARQL
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX st: <https://data.udir.no/kl06/v201906/status/status_>
select ?lp ?element ?urlData where {
    ?element a u:kompetansemaal_lk20 ; # veksle mellom å kjøre denne og neste linje for å teste begge typene
        # ?element a u:kjerneelement_lk20 ;
        u:status st:publisert ;
        u:url-data ?urlData ;
        u:tilhoerer-laereplan ?lp.
    ?lp u:status st:utgaatt
}
GROUP BY ?lp ?element ?urlData
ORDER BY ?lp
```
Testen feiler hvis du får noen resultater på en av typene (KM/KE).

### Test-regime 2: Sjekke noen stikkprøver:
Man kan selvfølgelig også ta stikkprøver via json, og da er disse gode kandidater å sjekke:
- [KM62](https://data.udir.no/kl06/v201906/kompetansemaal-lk20/KM62)
- [KM8319](https://data.udir.no/kl06/v201906/kompetansemaal-lk20/KM8319)
- [KM6028](https://data.udir.no/kl06/v201906/kompetansemaal-lk20/KM6028)
- [KE1125](https://data.udir.no/kl06/v201906/kjerneelementer-lk20/KE1125)
- [KE760](https://data.udir.no/kl06/v201906/kjerneelementer-lk20/KE760)
- [KE814](https://data.udir.no/kl06/v201906/kjerneelementer-lk20/KE814)

Testen feiler hvis noen av disse elementene har "status": "https://data.udir.no/kl06/v201906/status/status_publisert"

<br>

---
<a name="english"></a>
> **English version.** This page is part of [[Further development|engVidereutvikling]]<br>

Our reference: GREPF-2596, release date: ASAP (#fixmefirst)

# GREPF-2596 – Bug: The status of competence aims and core elements is not set to expired in an expired LK20 curriculum

## Background
We have received a report from one of our data consumers that there are many competence aims and core elements that are listed as published but belong to an expired curriculum.

This applies only to LK20, since many of these curricula were revised around Christmas, and we do not have much previous experience with setting them to expired. In LK06 we had the phenomenon of reusing competence aims across curricula and revisions.

In more detail: We have checked a little via SPARQL and found that we have 21 expired LK20 curricula, and all 965 associated competence aims have the status published. The same applies to 86 core elements.

The task our developers have been given has two parts, since it concerns both competence aims and core elements and their relation to the status "expired" of the curriculum they belong to. We will go through all _kompetansemaal_lk20_ and _kjerneelement_lk20_ that have a "tilhoerer-laereplan" with the status "utgaatt", and set these competence aims and core elements to expired in the load to the API.

## Testing
### Test regime 1: Check all the affected elements
The simplest way to test all the elements is to run two SPARQL queries, one for competence aims and one for core elements. Run the following query in the environment you are testing in (here we have [Beta](https://sparql-beta-data.udir.no/sparql) and [Prod](https://sparql-data.udir.no/sparql)):
``` SPARQL
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX st: <https://data.udir.no/kl06/v201906/status/status_>
select ?lp ?element ?urlData where {
    ?element a u:kompetansemaal_lk20 ; # switch between running this line and the next to test both types
        # ?element a u:kjerneelement_lk20 ;
        u:status st:publisert ;
        u:url-data ?urlData ;
        u:tilhoerer-laereplan ?lp.
    ?lp u:status st:utgaatt
}
GROUP BY ?lp ?element ?urlData
ORDER BY ?lp
```
The test fails if you get any results for one of the types (KM/KE).

### Test regime 2: Check some samples:
You can of course also take samples via json, and these are good candidates to check:
- [KM62](https://data.udir.no/kl06/v201906/kompetansemaal-lk20/KM62)
- [KM8319](https://data.udir.no/kl06/v201906/kompetansemaal-lk20/KM8319)
- [KM6028](https://data.udir.no/kl06/v201906/kompetansemaal-lk20/KM6028)
- [KE1125](https://data.udir.no/kl06/v201906/kjerneelementer-lk20/KE1125)
- [KE760](https://data.udir.no/kl06/v201906/kjerneelementer-lk20/KE760)
- [KE814](https://data.udir.no/kl06/v201906/kjerneelementer-lk20/KE814)

The test fails if any of these elements has "status": "https://data.udir.no/kl06/v201906/status/status_publisert"
