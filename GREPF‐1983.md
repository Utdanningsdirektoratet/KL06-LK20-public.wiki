> Denne siden er en del av [[videreutvikling]]<br>

---
Vår referanse: GREPF-1983, release-dato: 2024.12.02

# GREPF-1983 – Ny sluttvurdering, "modulvurdering" (boolsk egenskap på fagkode)

# Bakgrunn
Det innføres en tredje variant av vurdering, en ny sluttvurdering (det vi internt har kalt en "standpunkt light"), i forbindelse med vurdering av moduler i forberedende opplæring for voksne (FOV). Denne skal være sluttvurdering/summativ, men ikke full standpunkt. I dag har vi bare standpunkt ja/nei i kodeverket. Denne er nå fastsatt i forskrift/lov.

## Løsningsbeskrivelse
Vi legger til nytt flagg "Modulvurdering" på fagkoder i Grep, tilsvarende som vi i dag har "Standpunktvurdering". Dette løses med en ny boolsk egenskap under vurderingsordning (som er et array av vurderingsordninger), kalt "modulvurdering".

## Akseptansekrav:
### AK. 1: Oppslag i KL06
<u>Som</u> bruker av KL06<br>
<u>Når</u> jeg sår opp en URL for en fagkode<br>
<u>Så</u> vil jeg kunne se egenskapen "modulovurdering" i vurderingsordning-objektet med verdier "true"/"false" i henhold til det som er publisert

Obs: Det kan ta noen tid etter release av denne oppgaven til vi får "true"-verdier. Dette ligger i hendene på redaksjonelle krefter, men nedenfor har vi gjengitt et eksempel på hvordan dette vil se ut i JSON:<br>
![{61850168-13D9-4118-BC37-C96D109A8EF6}](https://raw.githubusercontent.com/wiki/Utdanningsdirektoratet/KL06-LK20-public/bilder/GREPF-1983_1.png)




