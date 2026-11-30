> Denne siden er en del av [[videreutvikling]]<br>
> For English, see [the English version below](#english)<br>
> Se også: [modulstrukturerte læreplaner](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/wiki/Modulstrukturerte-læreplaner)<br>
> Se også [[GREPF‐2041]], 'hentet-fra'<br>
> Merk av vi ikke vil få data (verdier) ut i Prod før etter at de første modustrukturerte læreplanene er fastsatt og publisert

---
Vår referanse: GREPF-2096, release: 2023-09-04

# "Opprinnelige-planer" i KL06

## Beskrivelse
Vi må kunne angi hvilke(n) læreplan(er) som en modulstrukturert læreplan er modellert ut fra (der de ikke er skrevet fra scratch). Dette for å gi mottaker mulighet til å behandle kopierte kompetansemål fra "samme" plan forskjellig fra kompetansemål kopiert fra en tredje plan.

Vi må både kunne angi LK20-plan i Grepadmin (Udir-internt system), og vi må legge til et array av referanser i KL06 (Grep-APIet) for læreplaner av typen laereplan_LK20.

## Brukerhistorie
Som konsument av data fra KL06, skal jeg kunne se at en [modulstrukturert læreplan](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/wiki/Modulstrukturerte-læreplaner) har kompetansemål som er hentet fra en annen læreplan.

## Løsningsbeskrivelse
'opprinnelige-planer' er en ny kobling/referanse i en læreplan som angir hvilke(t) læreplan(er) som den har hentet kompetansemål fra.  

Det er også verdt å merke seg at alle læreplaner av typen 'laereplan_lk20' får denne egenskapen i en json-representasjon, men det er kun de [modulstrukturerte](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/wiki/Modulstrukturerte-læreplaner) som får verdier til dem. Alle de andre får et tomt array.

### Kodeeksempel, json:
```json
{
  "kode": "CBA03-01",
  "opprinnelige-planer": [
    {
      "kode": "ABC01-03",
      "uri": "http://qa-psi.udir.no/kl06/ABC01-03",
      "url-data": "https://qa-data.udir.no/kl06/v201906/laaereplaner-lk20/ABC01-03",
      "tittel": "Navnet på den opprinnelige læreplanen...",
      "gyldighet": {
        "gyldig-fra": null,
        "gyldig-til": null
      },
      "id": "12f0aded-5ffa-4eff-988e-18940aa4f15f",
      " grep-type": "http://qa-psi.udir.no/ontologi/kl06/laereplan_lk20",
      "status": "https://qa-data.udir.no/kl06/v201906/status/status_publisert"
    }
  ]
}
```

<br>

---
<a name="english"></a>
> **English version.** This page is part of [[Further development|engVidereutvikling]]<br>

> See also: [module-structured curricula](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/wiki/Modulstrukturerte-læreplaner) (in Norwegian)<br>
> See also [GREPF-2041](GREPF‐2041#english), 'hentet-fra'<br>
> Note that we will not get data (values) in Prod until the first module-structured curricula have been adopted and published

Our reference: GREPF-2096, release: 2023-09-04

# "Opprinnelige-planer" (original curricula) in KL06

## Description
We must be able to state which curriculum or curricula a module-structured curriculum is modelled on (where it is not written from scratch). This is to let the recipient treat competence aims copied from the "same" curriculum differently from competence aims copied from a third curriculum.

We must be able to state the LK20 curriculum in Grepadmin (Udir's internal system), and we must add an array of references in KL06 (the Grep API) for curricula of the type laereplan_LK20.

## User story
As a consumer of data from KL06, I should be able to see that a [module-structured curriculum](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/wiki/Modulstrukturerte-læreplaner) has competence aims copied from another curriculum.

## Solution description
'opprinnelige-planer' is a new link/reference in a curriculum that gives which curriculum or curricula it has copied competence aims from.

It is also worth noting that all curricula of the type 'laereplan_lk20' get this property in a json representation, but only the [module-structured](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/wiki/Modulstrukturerte-læreplaner) ones get values for it. All the others get an empty array.

### Code example, json:
```json
{
  "kode": "CBA03-01",
  "opprinnelige-planer": [
    {
      "kode": "ABC01-03",
      "uri": "http://qa-psi.udir.no/kl06/ABC01-03",
      "url-data": "https://qa-data.udir.no/kl06/v201906/laaereplaner-lk20/ABC01-03",
      "tittel": "Navnet på den opprinnelige læreplanen...",
      "gyldighet": {
        "gyldig-fra": null,
        "gyldig-til": null
      },
      "id": "12f0aded-5ffa-4eff-988e-18940aa4f15f",
      " grep-type": "http://qa-psi.udir.no/ontologi/kl06/laereplan_lk20",
      "status": "https://qa-data.udir.no/kl06/v201906/status/status_publisert"
    }
  ]
}
```
