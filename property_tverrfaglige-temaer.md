> Denne siden er en del av [[Liste over properties/egenskaper i Grep|liste_properties]]

# "tverrfaglige-temaer"
På denne siden har vi slått sammen egenskapene "tverrfaglige-temaer-i-faget" (json) og det underliggende objektet i objektet, eller egenskapen, "tverrfaglige-temaer" (json og json-ld/rdf/sparql).

Når du leser en læreplan som dokument, er tverrfaglige temaer en del av kapittelet "Om faget". Vi kan si at dette kapittlet er læreplanens materialisering av "Overordnet del", som er ett av grunnlagsdokumentene for <a href="https://www.udir.no/laring-og-trivsel/lareplanverket/">Læreplanverket</a> (Kunnskapsløftet).

### Definisjon, "tverrfaglige-temaer" | Definition, "cross-curriculum-priorities"
-  @nob: "tverrfaglige-temaer": _Egenskap for laereplan_lk20 for å angi og beskrive hvilke(n) tverrfaglige tema(er) som er mest aktuelle for læreplanen_
- @eng: "cross-curriculum-priorities": _Attribute for laereplan_lk20 to indicate and describe which cross-curriculum-priorities are most relevant for the curriculum_

Den engelske "labelen" har vi lånt fra termen for <a href="https://www.australiancurriculum.edu.au/f-10-curriculum/cross-curriculum-priorities/">det konseptet som ligner mest på tverrfaglige temaer i de australske læreplanene, "cross curriculum priorities"</a>. De tre tverrfaglige temaene i Kunnskapsløftet er ikke den totale megnden temaer man kan jobbe tverrfaglig med, men tre prioriterte temaer.

Se også grep-typen [[tverrfaglig_tema_lk20|type_tverrfaglig_tema_lk20]].

##### Egenskap for:
- laereplan_lk20

<a name="eksempel_json"></a>
##### Eksempel, json:
Eksempelet nedenfor er hentet fra læreplanen <a href="https://data.udir.no/kl06/v201906/laereplaner-lk20/DRA01-02">DRA01-02</a>, og vi har kuttet etter det første tverrfaglige temaer-objektet (markert med "},,," nederst i json-koden).
```json
"tverrfaglige-temaer-i-faget": {
    "overskrift": {
        "tekst": [
            {
                "spraak": "default",
                "verdi": "Tverrfaglige temaer"
            },
            {
                "spraak": "nob",
                "verdi": "Tverrfaglige temaer"
            }
        ],
        "forskrift": true
    },
    "tverrfaglige-temaer": [
        {
            "overskrift": {
                "tekst": [
                    {
                        "spraak": "default",
                        "verdi": "Folkehelse og livsmestring"
                    },
                    {
                        "spraak": "nob",
                        "verdi": "Folkehelse og livsmestring"
                    }
                ],
                "forskrift": true
            },
            "beskrivelse": {
                "tekst": [
                    {
                        "spraak": "default",
                        "verdi": "<p>I teater og bevegelse handler det tverrfaglige temaet folkehelse og livsmestring om å forstå sammenhenger mellom trening og god helse, både fysisk og psykisk. Det innebærer å forstå hvordan helse og livsstil kan være avgjørende i skapende og utøvende arbeid, og om å ta gode livsvalg som har betydning for mestring og opplevelse av mening i eget liv.</p>"
                    },
                    {
                        "spraak": "nob",
                        "verdi": "<p>I teater og bevegelse handler det tverrfaglige temaet folkehelse og livsmestring om å forstå sammenhenger mellom trening og god helse, både fysisk og psykisk. Det innebærer å forstå hvordan helse og livsstil kan være avgjørende i skapende og utøvende arbeid, og om å ta gode livsvalg som har betydning for mestring og opplevelse av mening i eget liv.</p>"
                    }
                ],
                "forskrift": true
            },
            "forklaring": [],
            "referanse": {
                "kode": "TT1",
                "uri": "http://psi.udir.no/kl06/TT1",
                "url-data": "https://data.udir.no/kl06/v201906/tverrfaglige-temaer-lk20/TT1",
                "tittel": "Folkehelse og livsmestring",
                "gyldighet": {
                    "gyldig-fra": null,
                    "gyldig-til": null
                },
                "id": "4fbd99bd-0e3f-48b7-9de2-86086c50d5fc",
                "grep-type": "http://psi.udir.no/ontologi/kl06/tverrfaglig_tema_lk20",
                "status": "https://data.udir.no/kl06/v201906/status/status_publisert"
            }
        },,,
```

##### URI for "tverrfaglige-temaer" som attributt i json-ld/RDF/SPARQL
https://psi.udir.no/ontologi/kl06/tverrfaglige-temaer

I json-ld/rdf/sparql, tar vi ikke med kapitteloverskrifter, kun egenskapen "tverrfaglige-temaer" med referanser. Vi liker å si at dette er en mer datasentrisk tilnærming :sunglasses: 

##### Datatype for verdier
Objekter med objekter i objekter

### Verdt å merke seg om "tverrfaglige-temaer"
Hvis du ønsker å lese mer om grunnleggende ferdihgeter, kan du finne mer om dette på https://www.udir.no/laring-og-trivsel/lareplanverket/stotte/hva-er-tverrfaglige-temaer/.

### Et par sparql-spørringer om tverrfaglige temaer:
##### Finne læreplanene med færrest tverrfaglige temaer:
```sparql
# Alle av typen laereplan_lk20, sortert etter hvor mange TT de har
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
select distinct ?s ?tittel (COUNT (distinct ?tt ) as ?antTt) where {
    ?s a u:laereplan_lk20 ;
       u:tverrfaglige-temaer ?tt ;
       u:tittel ?tittel .
    FILTER (lang(?tittel) = "default")
} 
GROUP BY ?s ?tittel
ORDER BY ?antTt
```


##### Finne læreplaner som ikke har tverrfaglige temaer:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
select distinct ?s ?tittel (COUNT (distinct ?tt ) as ?antTt) where {
    ?s a u:laereplan_lk20 ;
       u:tittel ?tittel .
    FILTER (lang(?tittel) = "default")
    FILTER NOT EXISTS {?s u:tverrfaglige-temaer ?tt}
} 
GROUP BY ?s ?tittel
ORDER BY ?antTt
```
-->
Ukjent med SPARQL? <a href="https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste#graphdb-workbench-for-mennesker">Ta en kjapp titt her om hvordan du kjører spørringer</a>