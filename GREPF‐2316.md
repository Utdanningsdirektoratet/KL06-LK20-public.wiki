> - Denne siden er en del av [[videreutvikling]]<br>
> - Saken handler om at vi planlegger å fase ut gamle API 01.08.2024. Vi varsler om dette nå, slik at dere som er brukere av Grep kan ha tid til å komme til oss med eventuelle problemstillinger og innsigelser. ⚠️ Slike tilbakemeldinger vil vi ha innen utgangen av mai 2024 til e-postadressen [teknisk.grep@udir.no](mailto:teknisk.grep@udir.no).
> 
> - Våre teknikere vil utføre dette etter at ferieavviklingen er over, dvs. medio august.

---
Vår referanse: GREPF-2316, release-dato: 2024.08.01

# Utfasing av gamle API

Fra 1. august 2024 faser vi ut de gamle versjonene av Grep.
I dag er følgende versjoner tilgjengelige via [REST](https://data.udir.no/kl06/swagger/ui/index#/Rest):
- v201906: [Swagger-definisjoner for v201906](https://data.udir.no/swagger/docs/201906)
- v201802: [Swagger-definisjoner for v201802](https://data.udir.no/swagger/docs/201802)
- v201604: [Swagger-definisjoner for v201604](https://data.udir.no/swagger/docs/201604)

**⚠️Etter 1. august 2024 er det _kun_ v201906 som vil være tilgjengelig.⚠️**

Hensikten med å kjøre parallelle versjoner av Grep, har vært å gi datakonsumentene våre tid til å kunne skrive seg over til å bruke siste versjon. Så vidt vi kan se, har de aller aller fleste skrevet seg over og har kjørt v201906 en god stund allerede. I august vil nåværende versjon ha kjørt stabilt i fem år, og det er kun v201906 som har både LK06- og LK20-innhold. Denne utfasingen vil føre til at ressurser som til nå har vært brukt på å drifte og forvalte de gamle versjonene, frigis til drift, videreutvikling og forvaltning av gjeldende versjon.

Vi kan også nevne at vi ikke har noen konkrete planer om nye versjoner i overskuelig fremtid.

Denne utfasingen omfatter også fjerning av Greps SOAP- og OData-tjenester, slik at vi da kun står igjen med REST og RDF/SPARQL.
Vi varsler om dette nå, slik at dere som er brukere av Grep kan ha tid til å komme til oss med eventuelle problemstillinger og innsigelser. Slike tilbakemeldinger vil vi ha innen utgangen av mai 2024 til e-postadressen [teknisk.grep@udir.no](mailto:teknisk.grep@udir.no).