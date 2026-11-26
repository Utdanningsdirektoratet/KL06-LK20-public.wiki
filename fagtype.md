> Denne siden er en del av [[Ordliste]]

## Definisjon | Definition
- @nob: "fagtype": _Gruppering av fag etter Rundskriv Udir-1-[et gitt årstall]_
- @eng: "subject-type": _Grouping subjects according to Circular Udir-1-[a certain year]_

## Forekomster i dag
- `fagtype_grunnskolefag`: Grunnskolefag
- `fagtype_valgfag`: Valgfag
- `fagtype_fellesfag`: Fellesfag
- `fagtype_felles_programfag`: Felles programfag
- `fagtype_valgfritt_programfag`: Valgfritt programfag
- `fagtype_uspesifisert_programfag`: Uspesifisert programfag
- `fagtype_prosjekt_til_fordypning`: Prosjekt til fordypning
- `fagtype_yrkesfaglig_fordypning`: Yrkesfaglig fordypning
- `fagtype_individuell_opplaeringsplan`: Individuell opplæringsplan
- `fagtype_fov`: Forberedende opplæring for voksne

### "fagtype" i Grep
- "fagtype" er en egen type (grep-type) i datamodellen vår med URIen: "http://psi.udir.no/ontologi/kl06/fagtype"
- liste over forekomster: https://data.udir.no/kl06/v201906/fagtyper
- forekomster av grep-typen "fagtype" finner du som
  - **url-data** etter formen: "https:\/\/data.udir.no/kl06/v201906/fagtyper/\<en gitt "kode"\>"
  - **uri** etter formen: "http:\/\/psi.udir.no/kl06/\<en gitt "kode"\>"
  - Se [[REST-dokumentasjon av fagtype (json)|type_fagtype]] for beskrivelse av denne grep-typens egenskaper/properties

Merk at du kan bruke verdiene til både "url-data" og "uri" som globalt unike identifikatorer, ikke bare "id". Vi anbefaler "uri", siden den er _versjonsagnostisk_.

### Verdt å merke seg:
- Fagtype brukes på [[læreplan]], [[opplæringsfag]] og [[fagkoder|fagkode]]. Grupperingen følger rundskrivet Udir-1 for det aktuelle året.
