> Denne siden er en del av [[Liste over properties/egenskaper i Grep|liste_properties]]

# "fastsettelsestekst"

### Definisjon, "fastsettelsestekst" | Definition, "determination-text"
-  @nob: "fastsettelsestekst": _Fritekstfelt for læreplan for informasjon om hvem som har fastsatt læreplanen og om det finnes spesielle begrensninger for hvem som kan benytte læreplanen_
- @eng: "determination-text": _Free text field for "laereplan" and "laereplan_lk20" (curriculum) to hold information about who has established the curriculum and there are special restrictions on who can use use it_


##### Egenskap for:
- laereplan
- laereplan_lk20

<a name="eksempel_json"></a>
##### Eksempel, json:
Eksempelet nedenfor er hentet fra læreplanen <a href="https://data.udir.no/kl06/v201906/laereplaner-lk20/MAT01-05">MAT01-05</a>.
```json
"fastsettelsesinformasjon": {
    "fastsettelsestekst": [
        {
            "spraak": "default",
            "verdi": "Fastsett som forskrift av Kunnskapsdepartementet 15.11.2019. Eksamensordning fastsett av Kunnskapsdepartementet 29.06.2020."
        },
            {"spraak": "eng",
            "verdi": "Established as regulations by the Ministry of Education and Research on 15 November 2019. \nThe examination scheme was established by the Ministry of Education and Research on 29 June 2020."
        },
        {
            "spraak": "nno",
            "verdi": "Fastsett som forskrift av Kunnskapsdepartementet 15.11.2019. Eksamensordning fastsett av Kunnskapsdepartementet 29.06.2020."
        },
        {
            "spraak": "nob",
            "verdi": "Fastsatt som forskrift av Kunnskapsdepartementet 15.11.2019. Eksamensordning fastsatt av Kunnskapsdepartementet 29.06.2020."
        },
        {
            "spraak": "sme",
            "verdi": "Máhttodepartemeanta mearridan láhkaásahussan 15.11.2019. Eksamensordning fastsett av Kunnskapsdepartementet 29.06.2020"
        }
    ],
```

##### URI for "fastsettelsestekst" som attributt i json-ld/RDF/SPARQL
https://psi.udir.no/ontologi/kl06/fastsettelsestekst


##### Datatype for verdier
Array av [[språkversjonerte tekstobjekter|Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst]]