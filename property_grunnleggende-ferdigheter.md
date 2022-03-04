> Denne siden er en del av [[Liste over properties/egenskaper i Grep|liste_properties]]

# "grunnleggende-ferdigheter"
På denne siden har vi slått sammen egenskapene "grunnleggende-ferdigheter-i-faget" (json) og det underliggende objektet i objektet, eller egenskapen, "grunnleggende-ferdigheter" (json og json-ld/rdf/sparql).

Når du leser en læreplan som dokument, er grunnleggende ferdigheter en del av kapittelet "Om faget". Vi kan si at dette kapittlet er læreplanens materialisering av "Overordnet del", som er ett av grunnlagsdokumentene for <a href="https://www.udir.no/laring-og-trivsel/lareplanverket/">Læreplanverket</a> (Kunnskapsløftet).

### Definisjon, "grunnleggende-ferdigheter" | Definition, "basic-skills"
-  @nob: "grunnleggende-ferdigheter": _Egenskap for laereplan_lk20 for å angi hvilke(n) grunnleggende ferdighet(er) som er mest aktuelle for læreplanen_
- @eng: "basic-skills": _Attribute for laereplan_lk20 to indicate which basic skill(s) are most relevant for the curriculum_

##### Egenskap for:
- laereplan_lk20

I grep-typen "laereplan" finnes også tekstavsnitt om grunnleggende ferdigheter, men ikke som data (med referanse til typer) som her.

<a name="eksempel_json"></a>
##### Eksempel, json:
Eksempelet nedenfor er hentet fra læreplanen <a href="https://data.udir.no/kl06/v201906/laereplaner-lk20/DRA01-02">DRA01-02</a>, og vi har kuttet etter det første grunnleggende ferdigheter-objektet (markert med "},,," nederst i json-koden).
```json
"grunnleggende-ferdigheter-i-faget": {
    "overskrift": {
        "tekst": [
            {
                "spraak": "default",
                "verdi": "Grunnleggende ferdigheter"
            },
            {
                "spraak": "nob",
                "verdi": "Grunnleggende ferdigheter"
            }
            ],
            "forskrift": true
            },
    "grunnleggende-ferdigheter": [
        {
            "overskrift": {
                "tekst": [
                    {
                        "spraak": "default",
                        "verdi": "Muntlige ferdigheter"
                    },
                    {
                        "spraak": "nob",
                        "verdi": "Muntlige ferdigheter"
                    }
                ],
                "forskrift": true
            },
            "beskrivelse": {
                "tekst": [
                    {
                        "spraak": "default",
                        "verdi": "<p>Muntlige ferdigheter i teater og bevegelse innebærer å drøfte, diskutere og dele egen forståelse, tolkninger og observasjoner. Det innebærer å være med i samtaler, lytte til andres meninger og ideer, og å kommunisere sine egne. Videre innebærer det å drøfte skapende arbeidsmetoder, strategier og løsninger med andre.</p>"
                    },
                    {
                        "spraak": "nob",
                        "verdi": "<p>Muntlige ferdigheter i teater og bevegelse innebærer å drøfte, diskutere og dele egen forståelse, tolkninger og observasjoner. Det innebærer å være med i samtaler, lytte til andres meninger og ideer, og å kommunisere sine egne. Videre innebærer det å drøfte skapende arbeidsmetoder, strategier og løsninger med andre.</p>"
                    }
                ],
                "forskrift": true
            },
            "forklaring": [],
            "referanse": {
                "kode": "GF1",
                "uri": "http://psi.udir.no/kl06/GF1",
                "url-data": "https://data.udir.no/kl06/v201906/grunnleggende-ferdigheter-lk20/GF1",
                "tittel": "Muntlige ferdigheter",
                "gyldighet": {
                    "gyldig-fra": null,
                    "gyldig-til": null
                },
                "id": "4c7259cf-0623-4cd3-8745-e02d7bb3ee4b",
                "grep-type": "http://psi.udir.no/ontologi/kl06/grunnleggende_ferdighet_lk20",
                "status": "https://data.udir.no/kl06/v201906/status/status_publisert"
            }
        },
        {
            "overskrift": {
                "tekst": [
                    {
                        "spraak": "default",
                        "verdi": "Å kunne skrive"
                        },
                        {
                            "spraak": "nob",
                            "verdi": "Å kunne skrive"
                        }
                    ],
                    "forskrift": true
                },
                "beskrivelse": {
                    "tekst": [
                        {
                            "spraak": "default",
                            "verdi": "<p>Å kunne skrive i teater og bevegelse innebærer å drøfte, reflektere og analysere egne og andres bevegelsespraksiser. Det innebærer også å bruke fagspråk, skrift og symboler som verktøy for og dokumentasjon av egne arbeidsprosesser.</p>"
                        },
                        {
                            "spraak": "nob",
                            "verdi": "<p>Å kunne skrive i teater og bevegelse innebærer å drøfte, reflektere og analysere egne og andres bevegelsespraksiser. Det innebærer også å bruke fagspråk, skrift og symboler som verktøy for og dokumentasjon av egne arbeidsprosesser.</p>"
                        }
                        ],
                        "forskrift": true
                    },
                    "forklaring": [],
                    "referanse": {
                        "kode": "GF2",
                        "uri": "http://psi.udir.no/kl06/GF2",
                        "url-data": "https://data.udir.no/kl06/v201906/grunnleggende-ferdigheter-lk20/GF2",
                        "tittel": "Å kunne skrive",
                        "gyldighet": {
                            "gyldig-fra": null,
                            "gyldig-til": null
                        },
                        "id": "3dd652b3-5531-4daa-917e-5119d42a20ca",
                        "grep-type": "http://psi.udir.no/ontologi/kl06/runnleggende_ferdighet_lk20",
                        "status": "https://data.udir.no/kl06/v201906/status/status_publisert"
                    }
                },,,
```

##### URI for "grunnleggende-ferdigheter" som attributt i json-ld/RDF/SPARQL
https://psi.udir.no/ontologi/kl06/grunnleggende-ferdigheter

I json-ld/rdf/sparql, tar vi ikke med kapitteloverskrifter, kun egenskapen "grunnleggende-ferdigheter" med referanser. Vi liker å si at dette er en mer datasentrisk tilnærming :sunglasses: 

##### Datatype for verdier
Objekter med objekter i objekter

##### Verdt å merke seg om "grunnleggende-ferdigheter"
Hvis du ønsker å lese mer om grunnleggende ferdihgeter, kan du finne mer om dette på https://www.udir.no/laring-og-trivsel/rammeverk/rammeverk-for-grunnleggende-ferdigheter/. Her beskrives dette mer i detalj, og har også med mer detaljert informason om <a href="https://www.udir.no/globalassets/filer/laring-trivsel/arbeid-med-lareplaner/matriser-rammeverk-grunnleggende-ferdigheter2017.pdf">nivåbeskrivelser, uttrykt som matriser</a> (lenke til pdf).
###### "Fun fackt"
Internt i Udir, bruker mange forkortelsen "GRF" for "grunnleggende ferdigheter".

..
<!-- 
# Finne læreplanene med færrest grunnleggende ferdigheter:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
select distinct ?s (COUNT (distinct ?grf ) as ?antGrf) where {
    ?s a u:laereplan_lk20 ;
       u:grunnleggende-ferdigheter ?grf       
} 
GROUP BY ?s
ORDER BY ?antGrf
```
-->