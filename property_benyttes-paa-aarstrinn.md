> Denne siden er en del av [[Liste over properties/egenskaper i Grep|liste_properties]]<br>


# "benyttes-paa-aarstrinn"

## Definisjon, "benyttes-paa-aarstrinn" | Definition, "taught-in-year-levels"
-  @nob: "benyttes-paa-aarstrinn": _Egenskap for kompetansemålsett for å angi hvilke(t) årstrinn det benyttes på_
- @eng: "taught-in-year-levels": _Property for "kompetansemaalsett" (competence aim set) to specify which "aarstrinn" (year level(s)) it is used for_


##### Er attributt for typer:
- kompetansemaalsett
- kompetansemaalsett_lk20 (issue: mangler i RDF)

<a name="eksempel_json"></a>
##### Eksempel, json:
```json
{
"benyttes-paa-aarstrinn": [
    {
        "kode": "aarstrinn8",
        "uri": "http://psi.udir.no/kl06/aarstrinn8",
        "url-data": "https://data.udir.no/kl06/v201906/aarstrinn/aarstrinn8",
        "tittel": "Åttende årstrinn",
        "gyldighet": {
            "gyldig-fra": "2015-08-01T00:00:00",
            "gyldig-til": "2020-07-31T00:00:00"
        },
        "id": "http://psi.udir.no/laereplan/aarstrinn/aarstrinn8",
        "grep-type": "http://psi.udir.no/ontologi/kl06/aarstrinn",
        "status": "https://data.udir.no/kl06/v201906/status/status_publisert"
    },
    {
        "kode": "aarstrinn9",
        "uri": "http://psi.udir.no/kl06/aarstrinn9",
        "url-data": "https://data.udir.no/kl06/v201906/aarstrinn/aarstrinn9",
        "tittel": "Niende årstrinn",
        "gyldighet": {
            "gyldig-fra": "2015-08-01T00:00:00",
            "gyldig-til": "2020-07-31T00:00:00"
        },
        "id": "http://psi.udir.no/laereplan/aarstrinn/aarstrinn9",
        "grep-type": "http://psi.udir.no/ontologi/kl06/aarstrinn",
        "status": "https://data.udir.no/kl06/v201906/status/status_publisert"
    },
    {
        "kode": "aarstrinn10",
        "uri": "http://psi.udir.no/kl06/aarstrinn10",
        "url-data": "https://data.udir.no/kl06/v201906/aarstrinn/aarstrinn10",
        "tittel": "Tiende årstrinn",
        "gyldighet": {
            "gyldig-fra": "2015-08-01T00:00:00",
            "gyldig-til": "2020-07-31T00:00:00"
        },
        "id": "http://psi.udir.no/laereplan/aarstrinn/aarstrinn10",
        "grep-type": "http://psi.udir.no/ontologi/kl06/aarstrinn",
        "status": "https://data.udir.no/kl06/v201906/status/status_publisert"
    }
],
"etter-aarstrinn": [
    {
        "kode": "aarstrinn10",
        "uri": "http://psi.udir.no/kl06/aarstrinn10",
        "url-data": "https://data.udir.no/kl06/v201906/aarstrinn/aarstrinn10",
        "tittel": "Tiende årstrinn",
        "gyldighet": {
            "gyldig-fra": null,
            "gyldig-til": null
        },
        "id": "http://psi.udir.no/laereplan/aarstrinn/aarstrinn10",
        "grep-type": "http://psi.udir.no/ontologi/kl06/aarstrinn",
        "status": "https://data.udir.no/kl06/v201906/status/status_publisert"
    }
]
}
```
##### URI for aarstimer i json-ld/RDF/SPARQL
https://psi.udir.no/ontologi/kl06/benyttes-paa-aarstrinn

##### Datatype for verdier
Array av objekter

## Verdt å merke seg for "benyttes-paa-aarstrinn"
Konteksten for denne egenskapen er typene [[kompetansemaalsett|type_kompetansemaalsett]] og [[kompetansemaalsett_lk20|type_kompetansemaalsett_lk20]] i hhv. [[laereplan|type_laereplan]] og [[laereplan_lk20|type_laereplan_lk20]] og angir hvilke årstrinn som er i mengden som defineres i "[[etter-aarstrinn|property_etter-aarstrinn]]". Se json-eksempelet over. Her er kompetansemålsettet "etter 10. årstrinn", altså en angivelse av hva elevene skal kunne etter 10. årstrinn. Men opplæringen i dette kompetansemålsettet skjer i perioden 8. til og med 10. årstrinn.

Et slikt spenn av årstrinn kalles av mange "hovedtrinn". Hovedtrinn kan typisk være 1.-4., 5.-7. og 8.-10. i grunnskolen, mens videregående opplæring har som regel ett kompetansemålsett pr. årstrinn. Men dette spennet varierer noe fra læreplan til læreplan, og kan derfor ikke brukes som faste begrep. En endring fra LK06-læreplaner til LK20 er at dette spennet er kortere tidlig i grunnskolen enn det var tidligere. Noen læreplaner i LK20 (grunnskole) har endog mer eller mindre ett kompetansemålsett pr årstrrinn (med unntak av helt i starten (1.-2.)).

Felles for læreplaner med array av flere årstrinn i "benyttes-paa-aarstrinn" er at læreplanen ikke regulerer hvilke kompetansemål i kompetansemålsettet som gjelder for hvilket årstrinn innenfor spennet av årstrinn som er definert i dette attributtet. Det er det skolen/skoleeier som avgjør.