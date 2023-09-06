> Denne siden er en del av [[videreutvikling]]<br>
> Se også: [modulstrukturerte læreplaner for voksne](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/wiki/Modulstrukturerte-læreplaner-for-voksne)<br>
> Merk at vi ikke vil få data (verdier) ut i Prod før etter at de første modustrukturerte læreplanene er fastsatt og publisert

---
Vår referanse: GREPF-2041, release-dato: Ikke satt

# "laereplanstruktur" i KL06

## Brukerhistorie
Som konsument av data fra KL06, skal jeg kunne se om en læreplan er en [modulstrukturert læreplan for voksne](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/wiki/Modulstrukturerte-læreplaner-for-voksne) eller ikke.

## Løsningsbeskrivelse
'laereplanstruktur' er et ny attributt/egenskap for læreplaner av typen 'laereplan_lk20' som angir om en læreplan er en modulstrukturert læreplan for voksne eller ikke. Denne egenskapen vil fungere som en referanse til en ny grep-type, kalt "laereplanstruktur"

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