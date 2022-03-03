> Denne siden er en del av [[Liste over properties/egenskaper i Grep|liste_properties]]

Pedagogisk tekst som ikke er en del av forskrifsteksten, men skrevet av læreplanforfatterne eller de som forvalter læreplanen

# "formaal"

### Definisjon, "formaal-kapittel" | Definition, "purpose-chapter"
-  @nob: "formaal": _Egenskap for "laereplan" for formålskapittelet i læreplanen_
- @eng: "purpose-chapter": _Property for "laereplan" (curriculum) to hold the "formaal" (purpose) chapter of the curriculum_

##### Egenskap for:
- laereplan

<a name="eksempel_json"></a>
##### Eksempel, json:
Eksempelet nedenfor er hentet fra læreplanen <a href="https://data.udir.no/kl06/v201906/laereplaner/BKF3-01">BKF3-01</a>.
```json
"formaal-kapittel": {
    "overskrift": [
        {
            "spraak": "nob",
            "verdi": "Formål"
        },
        {
            "spraak": "nno",
            "verdi": "Føremål"
        },
        {
            "spraak": "sme",
            "verdi": "Ulbmil"
        },
        {
            "spraak": "eng",
            "verdi": "Purpose"
        },
        {
            "spraak": "smj",
            "verdi": "Ulmme"
        },
        {
            "spraak": "sma",
            "verdi": "Ulmie"
        },
        {
            "spraak": "default",
            "verdi": "Føremål"
        }
    ],
    "tekst": [
        {
            "spraak": "nno",
            "verdi": "<p class=\"grep\">Bøkkaren lagar fat, tynner og anna stavarbeid i tre. Bøkkarfaget medverkar til å ivareta deler av kulturarven og skal gjennom vedlikehald, reparasjon og produksjon av ulike bøkkararbeid i tre medverke til å dekkje etterspørsel etter produkt der treverket sine eigenskapar vert utnytta.   </p><p class=\"grep\">Opplæringa skal medverke til å ta vare på handverkstradisjonar i bøkkarfaget. Opplæringa skal leggje grunnlag for utvikling av evne til å sjå samanheng mellom materialbruk, arbeidsmåtar og funksjon ved aktuelle bøkkarprodukt. Opplæringa skal stimulere evne til produktutvikling bygd på tradisjonelle materialar og metodar.   </p><p class=\"grep\">Fullført og bestått opplæring fører fram til sveinebrev. Yrkestittel er bøkkar.</p>"
        },
        {
            "spraak": "default",
            "verdi": "<p class=\"grep\">Bøkkaren lagar fat, tynner og anna stavarbeid i tre. Bøkkarfaget medverkar til å ivareta deler av kulturarven og skal gjennom vedlikehald, reparasjon og produksjon av ulike bøkkararbeid i tre medverke til å dekkje etterspørsel etter produkt der treverket sine eigenskapar vert utnytta.   </p><p class=\"grep\">Opplæringa skal medverke til å ta vare på handverkstradisjonar i bøkkarfaget. Opplæringa skal leggje grunnlag for utvikling av evne til å sjå samanheng mellom materialbruk, arbeidsmåtar og funksjon ved aktuelle bøkkarprodukt. Opplæringa skal stimulere evne til produktutvikling bygd på tradisjonelle materialar og metodar.   </p><p class=\"grep\">Fullført og bestått opplæring fører fram til sveinebrev. Yrkestittel er bøkkar.</p>"
        }
    ]
},
```

##### URI for "formaal" som attributt i json-ld/RDF/SPARQL
https://psi.udir.no/ontologi/kl06/formaal
For json-ld/RDF/SPARQL er dette elemenetet er "forflatet" og viser kun innholdet i det språkversjonerte "tekst"-attributttet til json-objektet "formaal-kapittel". Se artikkelen "<a href="https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Forflatning-av-objekter-og-oppløfting-av-attributter,-JSON-VS-JSON-LD">Forflatning av objekter og oppløfting av attributter, JSON VS JSON-LD</a> i SPARQL-wikien vår.


##### Datatype for verdier
Array av [[språkversjonerte tekstobjekter|Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst]]

..
<!-- 
```sparql
# Det korteste eksempelet:
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
select distinct *  where {
    ?s u:formaal ?formaal .
    bind(strlen(?formaal) as ?AntTegn)
} ORDER BY ?AntTegn
```
-->