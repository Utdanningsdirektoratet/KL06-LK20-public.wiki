> Denne siden er en del av [[videreutvikling]]<br>
> For English, see [the English version below](#english)<br>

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

<br>

---
<a name="english"></a>
> **English version.** This page is part of [[Further development|engVidereutvikling]]<br>

Our reference: GREPF-1983, release date: 2024.12.02

# GREPF-1983 – New final assessment, "modulvurdering" (boolean property on subject codes)

# Background
A third variant of assessment is being introduced, a new final assessment (what we have internally called a "standpunkt light"), in connection with the assessment of modules in preparatory education for adults (FOV). It is to be a final/summative assessment, but not a full overall achievement assessment (standpunkt). Today we only have overall achievement assessment yes/no in the code set. This has now been laid down in regulation/law.

## Solution description
We add a new flag "Modulvurdering" (module assessment) on subject codes in Grep, similar to the "Standpunktvurdering" we have today. This is solved with a new boolean property under vurderingsordning (which is an array of assessment schemes), called "modulvurdering".

## Acceptance criteria:
### AC 1: Lookup in KL06
<u>As</u> a user of KL06<br>
<u>When</u> I look up a URL for a subject code<br>
<u>Then</u> I will be able to see the property "modulvurdering" in the vurderingsordning object, with the values "true"/"false" according to what has been published

Note: It may take some time after the release of this task before we get "true" values. This is in the hands of the editorial staff, but below we show an example of what it will look like in JSON:<br>
![{61850168-13D9-4118-BC37-C96D109A8EF6}](https://raw.githubusercontent.com/wiki/Utdanningsdirektoratet/KL06-LK20-public/bilder/GREPF-1983_1.png)
