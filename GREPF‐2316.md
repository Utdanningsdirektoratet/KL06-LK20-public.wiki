> - Denne siden er en del av [[videreutvikling]]<br>
> - For English, see [the English version below](#english)<br>
> - Saken handler om at vi planlegger å fase ut gamle API 26.08.2024 mellom 16:00 og 18:00. Vi varsler om dette nå, slik at dere som er brukere av Grep kan ha tid til å komme til oss med eventuelle problemstillinger og innsigelser. ~~⚠️ Slike tilbakemeldinger vil vi ha innen utgangen av mai 2024 til e-postadressen [teknisk.grep@udir.no](mailto:teknisk.grep@udir.no).~~ <sup>(fristen er utløpt)</sup>
> 


---
Vår referanse: GREPF-2316, release-dato: 2024.08.26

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

<br>

---
<a name="english"></a>
> **English version.** This page is part of [[Further development|engVidereutvikling]]<br>

> This case is about our plan to phase out the old APIs on 26.08.2024 between 16:00 and 18:00. We are giving notice now, so that those of you who use Grep have time to come to us with any issues and objections. ~~⚠️ We want such feedback by the end of May 2024 at the email address [teknisk.grep@udir.no](mailto:teknisk.grep@udir.no).~~ <sup>(the deadline has passed)</sup>

Our reference: GREPF-2316, release date: 2024.08.26

# Phasing out old APIs

From 1 August 2024 we are phasing out the old versions of Grep.
Today the following versions are available via [REST](https://data.udir.no/kl06/swagger/ui/index#/Rest):
- v201906: [Swagger definitions for v201906](https://data.udir.no/swagger/docs/201906)
- v201802: [Swagger definitions for v201802](https://data.udir.no/swagger/docs/201802)
- v201604: [Swagger definitions for v201604](https://data.udir.no/swagger/docs/201604)

**⚠️After 1 August 2024 _only_ v201906 will be available.⚠️**

The purpose of running parallel versions of Grep has been to give our data consumers time to move over to the latest version. As far as we can see, the vast majority have moved over and have been running v201906 for a good while already. In August the current version will have run stably for five years, and only v201906 has both LK06 and LK20 content. This phase-out will free up resources that have so far been used to operate and maintain the old versions, for the operation, further development and maintenance of the current version.

We can also mention that we have no concrete plans for new versions in the foreseeable future.

This phase-out also includes the removal of Grep's SOAP and OData services, so that we are left with only REST and RDF/SPARQL.
We are giving notice now, so that those of you who use Grep have time to come to us with any issues and objections. We want such feedback by the end of May 2024 at the email address [teknisk.grep@udir.no](mailto:teknisk.grep@udir.no).
