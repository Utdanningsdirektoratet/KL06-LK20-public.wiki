> - Denne siden er en del av [[videreutvikling]]<br>
> - Det å rette feilen som er beskrevet nedenfor, medfører i prinsippet et kontraktsbrudd i v201906. Derfor sender vi dette ut på høring blant brukerne våre. [Gi oss tilbakemelding](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/wiki/Ta-kontakt-med-oss) innen 24.11.2023 om dette vil skape problemer for ditt system om vi fjerner disse json-objektene

---
Vår referanse: GREPF-2098, release-dato: Ikke satt

# Erstatter/erstattes-av-koblinger skal ikke ha gyldighet

## Bakgrunn
Erstatter/erstatter-av-referanser har ingen egen gyldighet i databasen, men ved en inkurie har json-objektet gyldighet sneket seg med, slik at vi får slike ting som dette:
```json
"erstatter":[
   {
      "kode":"YRK3Z01",
      "uri":"http://psi.udir.no/kl06/YRK3Z01",
      "url-data":"https://data.udir.no/kl06/v201906/opplaeringsfag/YRK3Z01",
      "tittel":"Yrkessjåførfaget",
      "gyldighet":{
         "gyldig-fra":null,
         "gyldig-til":null
      },
      "id":"uuid:6b5efb1d-ea6d-49ac-939b-60ced46b2176",
      "grep-type":"http://psi.udir.no/ontologi/kl06/opplaeringsfag",
      "status":"https://data.udir.no/kl06/v201906/status/status_utgaatt"
   }
],
"erstattes-av":[
   {
      "kode":"YRK3Z03",
      "uri":"http://psi.udir.no/kl06/YRK3Z03",
      "url-data":"https://data.udir.no/kl06/v201906/opplaeringsfag/YRK3Z03",
      "tittel":"Yrkessjåførfaget",
      "gyldighet":{
         "gyldig-fra":null,
         "gyldig-til":null
      },
      "id":"uuid:5b8ef8ae-9826-45ca-819b-137b06a6f26c",
      "grep-type":"http://psi.udir.no/ontologi/kl06/opplaeringsfag",
      "status":"https://data.udir.no/kl06/v201906/status/status_publisert"
   }
]
```
Eksempelet er hentet fra https://data.udir.no/kl06/v201906/opplaeringsfag/YRK3Z02

Ingen av disse gyldighetsobjektene har noen faktiske datoer i data – de er alltid tomme.

Følgende grep-typer er berørt av denne feilen:
- fagkode
- laereplan
- laereplan_lk20
- opplaeringsfag
- programomraade
- utdanningsprogram

