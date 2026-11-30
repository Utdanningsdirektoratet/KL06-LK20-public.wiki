> Denne siden er en del av [[videreutvikling]]<br>
> For English, see [the English version below](#english)<br>
> Se også: [modulstrukturerte læreplaner](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/wiki/Modulstrukturerte-læreplaner)<br>
> Se også: [GREPF-2096](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/wiki/GREPF‐2096)<br>
> Merk at vi ikke vil få data (verdier) ut i Prod før etter at de første modustrukturerte læreplanene er fastsatt og publisert

---
Vår referanse: GREPF-2041, release: 2023-05-31

# "Hentet fra" i KL06

## Brukerhistorie
Som konsument av data fra KL06, skal jeg kunne se at et kompetansemål i en [modulstrukturert læreplan](Modulstrukturerte-læreplaner) er hentet fra en annen læreplan.

## Løsningsbeskrivelse
Hentet-fra' er en ny kobling/referanse på kompetansemål som angir original-kompetansemålet som er kopiert. Dette ligner mye på "gjenbruk-av", og selv om det som regel for mottaker er mest interessant å vite hvilken læreplan og hvilket kompetansemålsett dette er hentet fra, så kan man få denne informasjonen ved å slå opp detaljvisning av original-kompetansemålet. Vi nøyer oss derfor med vanlig referanse (id, url-data, type, etc). 

Denne referansen skal kun vises dersom kompetansemålet er uendret etter henting i det Udir-interne systemet Læreplanutvikleren (v0).

Det er også verdt å merke seg at alle læreplaner av typen 'laereplan_lk20' får denne egenskapen i en json-representasjon, men det er kun de [modulstrukturerte](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/wiki/Modulstrukturerte-læreplaner) som får verdier til dem. Alle de andre får verdien 'null'.

### Kodeeksempel, json:
```json
{
  "kode": "KM7654321",
  "hentet-fra": {
    "kode": "KM1234567",
    "uri": "http://qa-psi.udir.no/kl06/KM1234567",
    "url-data": "https://qa-data.udir.no/kl06/v201906/kompetansemaal-lk20/KM1234567",
    "tittel": "lytte til og forstå enkel og tydelig tale osv. osv...",
    "gyldighet": {
      "gyldig-fra": null,
      "gyldig-til": null
    },
    "id": "12f0aded-5ffa-4eff-988e-18940aa4f15f",
    " grep-type": "http://qa-psi.udir.no/ontologi/kl06/kompetansemaal_lk20",
    "status": "https://qa-data.udir.no/kl06/v201906/status/status_publisert"
  }
}
```

<br>

---
<a name="english"></a>
> **English version.** This page is part of [[Further development|engVidereutvikling]]<br>

> See also: [module-structured curricula](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/wiki/Modulstrukturerte-læreplaner) (in Norwegian)<br>
> See also: [GREPF-2096](GREPF‐2096#english)<br>
> Note that we will not get data (values) in Prod until the first module-structured curricula have been adopted and published

Our reference: GREPF-2041, release: 2023-05-31

# "Hentet fra" (copied from) in KL06

## User story
As a consumer of data from KL06, I should be able to see that a competence aim in a [module-structured curriculum](Modulstrukturerte-læreplaner) has been copied from another curriculum.

## Solution description
'hentet-fra' is a new link/reference on competence aims that gives the original competence aim that has been copied. This is much like "gjenbruk-av", and even though the recipient is usually most interested in knowing which curriculum and which competence aim set it was copied from, this information can be found by looking up the detailed view of the original competence aim. We therefore settle for an ordinary reference (id, url-data, type, etc.).

This reference is only shown if the competence aim is unchanged after it was copied in Udir's internal system Læreplanutvikleren (v0).

It is also worth noting that all curricula of the type 'laereplan_lk20' get this property in a json representation, but only the [module-structured](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/wiki/Modulstrukturerte-læreplaner) ones get values for it. All the others get the value 'null'.

### Code example, json:
```json
{
  "kode": "KM7654321",
  "hentet-fra": {
    "kode": "KM1234567",
    "uri": "http://qa-psi.udir.no/kl06/KM1234567",
    "url-data": "https://qa-data.udir.no/kl06/v201906/kompetansemaal-lk20/KM1234567",
    "tittel": "lytte til og forstå enkel og tydelig tale osv. osv...",
    "gyldighet": {
      "gyldig-fra": null,
      "gyldig-til": null
    },
    "id": "12f0aded-5ffa-4eff-988e-18940aa4f15f",
    " grep-type": "http://qa-psi.udir.no/ontologi/kl06/kompetansemaal_lk20",
    "status": "https://qa-data.udir.no/kl06/v201906/status/status_publisert"
  }
}
```
