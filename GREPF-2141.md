> Denne siden er en del av [[videreutvikling]]<br>
> For English, see [the English version below](#english)<br>
> Se også: [modulstrukturerte læreplaner](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/wiki/Modulstrukturerte-læreplaner)<br>
> Merk at vi ikke vil få data (verdier) ut i Prod før etter at de første modustrukturerte læreplanene er fastsatt og publisert

---
Vår referanse: GREPF-2141, release-dato: 2023.11.15

# "laereplanstruktur" i KL06

## Brukerhistorie
Som konsument av data fra KL06, skal jeg kunne se om en læreplan er en [modulstrukturert læreplan](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/wiki/Modulstrukturerte-læreplaner) eller ikke.

## Løsningsbeskrivelse
'laereplanstruktur' er et ny attributt/egenskap for læreplaner av typen 'laereplan_lk20' som angir om en læreplan er en modulstrukturert læreplan eller ikke. Denne egenskapen vil fungere som en referanse til en ny grep-type, kalt "laereplanstruktur"

Alle LK-20-planer får da et nytt json-objekt som nedenfor, enten:<br>
A ("vanlig" læreplan):<br>
```json
   {
   "laereplanstruktur":{
      "kode":"laereplanstruktur_1",
      "uri":"http://psi.udir.no/kl06/laereplanstruktur_1",
      "url-data":"https://data.udir.no/kl06/v201906/laereplanstruktur/laereplanstruktur_1",
      "tittel": "vanlig",
      "gyldighet":{
         "gyldig-fra":null,
         "gyldig-til":null
      },
      "id":"en eller annen id...",
      "grep-type":"http://psi.udir.no/ontologi/kl06/laereplanstruktur",
      "status":"https://data.udir.no/kl06/v201906/status/status_publisert"
   }
 }
```
eller:<br>
B (modulstrukturert læreplan):<br>
```json
   {
   "laereplanstruktur":{
      "kode":"laereplanstruktur_2",
      "uri":"http://psi.udir.no/kl06/laereplanstruktur_2",
      "url-data":"https://data.udir.no/kl06/v201906/laereplanstruktur/laereplanstruktur_2",
      "tittel": "modulstrukturert",
      "gyldighet": {
          "gyldig-fra":null,
          "gyldig-til":null
      },
      "id":"en eller annen id...",
      "grep-type":"http://psi.udir.no/ontologi/kl06/laereplanstruktur",
      "status":"https://data.udir.no/kl06/v201906/status/status_publisert"
   }
}
```

<br>

---
<a name="english"></a>
> **English version.** This page is part of [[Further development|engVidereutvikling]]<br>

> See also: [module-structured curricula](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/wiki/Modulstrukturerte-læreplaner) (in Norwegian)<br>
> Note that we will not get data (values) in Prod until the first module-structured curricula have been adopted and published

Our reference: GREPF-2141, release date: 2023.11.15

# "laereplanstruktur" (curriculum structure) in KL06

## User story
As a consumer of data from KL06, I should be able to see whether a curriculum is a [module-structured curriculum](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/wiki/Modulstrukturerte-læreplaner) or not.

## Solution description
'laereplanstruktur' is a new attribute/property for curricula of the type 'laereplan_lk20' that indicates whether a curriculum is a module-structured curriculum or not. The property works as a reference to a new grep-type, called "laereplanstruktur"

All LK20 curricula then get a new json object as below, either:<br>
A ("ordinary" curriculum):<br>
```json
   {
   "laereplanstruktur":{
      "kode":"laereplanstruktur_1",
      "uri":"http://psi.udir.no/kl06/laereplanstruktur_1",
      "url-data":"https://data.udir.no/kl06/v201906/laereplanstruktur/laereplanstruktur_1",
      "tittel": "vanlig",
      "gyldighet":{
         "gyldig-fra":null,
         "gyldig-til":null
      },
      "id":"en eller annen id...",
      "grep-type":"http://psi.udir.no/ontologi/kl06/laereplanstruktur",
      "status":"https://data.udir.no/kl06/v201906/status/status_publisert"
   }
 }
```
or:<br>
B (module-structured curriculum):<br>
```json
   {
   "laereplanstruktur":{
      "kode":"laereplanstruktur_2",
      "uri":"http://psi.udir.no/kl06/laereplanstruktur_2",
      "url-data":"https://data.udir.no/kl06/v201906/laereplanstruktur/laereplanstruktur_2",
      "tittel": "modulstrukturert",
      "gyldighet": {
          "gyldig-fra":null,
          "gyldig-til":null
      },
      "id":"en eller annen id...",
      "grep-type":"http://psi.udir.no/ontologi/kl06/laereplanstruktur",
      "status":"https://data.udir.no/kl06/v201906/status/status_publisert"
   }
}
```
