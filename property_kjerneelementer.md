> Denne siden er en del av [[Liste over properties/egenskaper i Grep|liste_properties]]

# "kjerneelementer"
På denne siden har vi slått sammen egenskapene "kjerneelementer-i-faget" (json) og det underliggende objektet i objektet, eller egenskapen, "kjerneelementer" (json og json-ld/rdf/sparql).

Når du leser en læreplan som dokument, er tverrfaglige temaer en del av kapittelet "Om faget". Vi kan si at dette kapittlet er læreplanens materialisering av "Overordnet del", som er ett av grunnlagsdokumentene for <a href="https://www.udir.no/laring-og-trivsel/lareplanverket/">Læreplanverket</a> (Kunnskapsløftet).

### Definisjon, "kjerneelementer" | Definition, "core-elements"
-  @nob: "kjerneelementer: _Egenskap for laereplan_lk20 for å angi og beskrive hvilke(n) tverrfaglige tema(er) som gjelder for læreplanen_
- @eng: "core-elements": _Attribute for laereplan_lk20 to indicate and describe which "kjerneelementer" (core-elements) applies to the curriculum_

Se også grep-typen [[kjerneelement_lk20|type_kjerneelement_lk20]].

##### Egenskap for:
- laereplan_lk20

<a name="eksempel_json"></a>
##### Eksempel, json:
Eksempelet nedenfor er hentet fra læreplanen <a href="https://data.udir.no/kl06/v201906/laereplaner-lk20/DRA01-02">DRA01-02</a>, og vi har kuttet etter det første kjerneelementet (markert med "},,," nederst i json-koden).
```json
"kjerneelementer-i-faget": {
    "overskrift": {
        "tekst": [
            {
                "spraak": "default",
                "verdi": "Kjerneelementer"
            },
            {
                "spraak": "nob",
                "verdi": "Kjerneelementer"
            }
        ],
        "forskrift": true
    },
    "kjerneelementer": [
        {
            "kode": "KE869",
            "uri": "http://psi.udir.no/kl06/KE869",
            "url-data": "https://data.udir.no/kl06/v201906/kjerneelementer-lk20/KE869",
            "tittel": "Skuespilleren",
            "gyldighet": {
                "gyldig-fra": null,
                "gyldig-til": null
            },
            "id": "32a6ef4c-bef7-4818-9086-09755afa4785",
            "grep-type": "http://psi.udir.no/ontologi/kl06/kjerneelement_lk20",
            "status": "https://data.udir.no/kl06/v201906/status/status_publisert"
        },,,
```

##### URI for "kjerneelementer" som attributt i json-ld/RDF/SPARQL
https://psi.udir.no/ontologi/kl06/kjerneelementer

I json-ld/rdf/sparql, tar vi ikke med kapitteloverskrifter, kun egenskapen "kjerneelementer" med referanser. Vi liker å si at dette er en mer datasentrisk tilnærming :sunglasses: 

##### Datatype for verdier
Objekter med objekter i objekter

### Verdt å merke seg om "kjerneelementer"
Hvis du ønsker å lese mer om kjerneelementer, kan du finne mer om dette på https://www.udir.no/laring-og-trivsel/lareplanverket/stotte/hva-er-kjerneelementer/.