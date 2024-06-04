> _Merk at beskrivelsene under omfatter [læreplaner for voksne etter Opplæringslova](https://hkdir.no/voksenopplaering/modulstrukturert-opplaering-for-voksne) (og ikke [læreplaner i norsk og samfunnskunnskap for voksne innvandrere etter Integreringsloven](https://www.kompetansenorge.no/Norsk-og-samfunnskunnskap/Lareplan/))_<br>

> _Vi vet at forskrift til opplæringslova skal på høring. Derfor må vi også ta forbehold om at det kan komme endringer i det vi har beskrevet her som følge av en revidert forskrift._

#### Relaterte saker (utvikling/videreutvikling):
- [[GREPF‐2041]] 'hentet-fra'-relasjon mellom kompetansemål (ferdigutviklet og produksjonssatt)
- [[GREPF‐2096]] 'opprinnelig-plan'-relasjon mellom læreplaner (ferdigutviklet og produksjonssatt)
- [[GREPF-2141]] 'laereplanstruktur' – nytt attributt for å markere om en læreplan er modulstrukturert eller ikke (ferdigutviklet og produksjonssatt)

## Bakgrunn:
Fra høsten 2024 tas to nye læreplanvarianter i bruk via Grep:
- Forberedende opplæring for voksne (FOV)
- Videregåense opplæring for voksne (VOV)

Utviklingen av disse læreplanene er et samarbeid mellom Utdanningsdirektoratet (Udir) og Direktoratet for høyere utdanning og kompetanse (HK-dir).

En konsekvens av dette, er at vi nå har en ny målgruppe for læreplaner, nemlig voksne. Beskrivelsen nedenfor viser hvordan disse planene skiller seg fra de "vanlige" læreplanene vi allerede har i Grep. Det vi i praksis har gjort, er at vi har foretatt noen endringer på allerede eksisterende typer/klasser og properties/egenskaper, i tillegg til noen redaksjonelle tillegg for å skille dem fra læreplanene vi kjenner fra før. Dette medfører med andre ord ingen brudd i teknisk kontrakt – vi er fortsatt i v201906-versjonen av Grep.

[Les mer om modulstrukturert opplæring på HK-dir sine sider)](https://hkdir.no/voksenopplaering/modulstrukturert-opplaering-for-voksne/hva-er-modulstrukturert-opplaering).  
## Beskrivelse:
### Identifisering av modulstruktrukturerte læreplaner i Grep:
De modulstrukturerte læreplanene vil være av grep-typen 'laereplan_lk20' og de vil kunne identifiseres som en "voksen-plan" gjennom følgende av læreplanens egenskaper:
- Egenskapen "laereplanstruktur" med koden "laereplanstruktur_2", og tittelen "Modulstrukturert". De ordinære/vanlige læreplanene vil ha koden "laereplanstruktur_1" med tittelen "Vanlig".
- Egenskapen (arrayet) `merkelapper` der `kode` er  "for_voksenopplaering"

Her er et eksempel på hvordan en modulstrukturert læreplan vil kunne se ut i json (her har vi kun tatt med de egenskapene som er viktige for å forstå sammenhenhengen):

```json
{
    "id": "1ba744ea-0a29-4dc2-8f96-b0ebb933f6eb",
    "kode": "FOV01-01",
    "uri": "http://psi.udir.no/kl06/FOV01-01",
    "url-data": "https://data.udir.no/kl06/v201906/laereplaner-lk20/FOV01-01",
    "tittel": {
        "tekst": [
            {
                "spraak": "default",
                "verdi": "Læreplan i grunnmodul – forberedende opplæring for voksne"
            },
            {
                "spraak": "nob",
                "verdi": "Læreplan i grunnmodul – forberedende opplæring for voksne"
            }
        ],
        "grep-type": "http://psi.udir.no/ontologi/kl06/laereplan_lk20",
        "status": "https://data.udir.no/kl06/v201906/status/status_publisert",
        "laereplanstruktur": {
            "kode": "laereplanstruktur_2",
            "uri": "http://psi.udir.no/kl06/laereplanstruktur_2",
            "url-data": "https://data.udir.no/kl06/v201906/laereplanstruktur/laereplanstruktur_2",
            "tittel": "Modulstrukturert",
            "gyldighet": {
                "gyldig-fra": null,
                "gyldig-til": null
            },
            "id": "uuid:dd3dc435-d047-4984-b3af-aae1778a24dd",
            "grep-type": "http://psi.udir.no/ontologi/kl06/laereplanstruktur",
            "status": "https://data.udir.no/kl06/v201906/status/status_publisert"
        },
        "opplaeringsnivaa": [
            {
                "kode": "opplaeringsnivaa_grunnskole",
                "uri": "http://psi.udir.no/kl06/opplaeringsnivaa_grunnskole",
                "url-data": "https://data.udir.no/kl06/v201906/opplaeringsnivaa/opplaeringsnivaa_grunnskole",
                "tittel": "Grunnskole",
                "gyldighet": {
                    "gyldig-fra": null,
                    "gyldig-til": null
                },
                "id": "http://psi.udir.no/ontologi/opplaeringsnivaa_grunnskole",
                "grep-type": "http://psi.udir.no/ontologi/kl06/opplaeringsnivaa",
                "status": "https://data.udir.no/kl06/v201906/status/status_publisert"
            }
        ],
        "merkelapper": [
            {
                "kode": "for_voksenopplaering",
                "uri": "http://psi.udir.no/kl06/for_voksenopplaering",
                "url-data": "https://data.udir.no/kl06/v201906/merkelapper/for_voksenopplaering",
                "tittel": "For voksenopplæring",
                "gyldighet": {
                    "gyldig-fra": null,
                    "gyldig-til": null
                },
                "id": "http://psi.udir.no/kl06/merkelapp_for_voksenopplaering",
                "grep-type": "http://psi.udir.no/ontologi/kl06/merkelapp",
                "status": "https://data.udir.no/kl06/v201906/status/status_publisert"
            }
        ],
        "vurderingsordning-kapittel": {
            "overskrift": {
                "tekst": [
                    {
                        "spraak": "default",
                        "verdi": "Vurderingsordning"
                    },
                    {
                        "spraak": "nob",
                        "verdi": "Vurderingsordning"
                    }
                ],
                "forskrift": true
            },
            "beskrivelse": {
                "tekst": [],
                "forskrift": true
            },
            "forklaring": []
        },
        "vurderingsordninger-kapittel": {
            "overskrift": {
                "tekst": [
                    {
                        "spraak": "default",
                        "verdi": "Vurderingsordning"
                    },
                    {
                        "spraak": "nob",
                        "verdi": "Vurderingsordning"
                    }
                ],
                "forskrift": true
            },
            "vurderingsordninger": [
                {
                    "overskrift": {
                        "tekst": [
                            {
                                "spraak": "default",
                                "verdi": "Modulvurdering"
                            },
                            {
                                "spraak": "nob",
                                "verdi": "Modulvurdering"
                            }
                        ],
                        "forskrift": true
                    },
                    "beskrivelse": {
                        "tekst": [
                            {
                                "spraak": "default",
                                "verdi": "<p>Deltakeren skal ha én vurdering.</p><p>Karakteruttrykket som skal brukes er deltatt, ikke deltatt.</p>"
                            },
                            {
                                "spraak": "nob",
                                "verdi": "<p>Deltakeren skal ha én vurdering.</p><p>Karakteruttrykket som skal brukes er deltatt, ikke deltatt.</p>"
                            }
                        ],
                        "forskrift": true
                    },
                    "forklaring": []
                }
            ]
        },
        "opprinnelige-planer": []
    }
}
```

#### Læreplanstruktur som egen Grep-type
Vi har lagt det opp slik at du kan slå opp forekomster av de ulike læreplanstruktur-elementene via endepunktet https://data.udir.no/kl06/v201906/laereplanstruktur

##### Detaljvisning
Oppslag på en forekomst av læreplanstruktur: f.eks https://data.udir.no/kl06/v201906/laereplanstruktur/laereplanstruktur_2

På den måten blir de (til nå) to læreplanstruktur-elementene selvstendige objekter det kan refereres til i læreplanene slik vi viste i det første json-eksempelet, akkurat som for merkelapp (altså via verdien til egenskapen "url-data").

### Målgrupper
De modulstrukturerte læreplanene omfatter
- **Forberedende opplæring for voksne (FOV)**
	- identifiseres gjennom (i tillegg til læreplanstruktur og merkelapp som beskrevet over)
		- læreplanens 'fagtype' "grunnskolefag" **og**
	>	- at kompetansemålsettene til læreplanen refererer til opplæringsfag som har egenskapen "for-aarstrinn" med verdien "10. årstrinn"
- **Videregåense opplæring for voksne (VOV)**
	- identifiseres gjennom (i tillegg til læreplanstruktur og merkelapp som beskrevet over)
		- læreplanens 'fagtype' "felles programfag" eller "fellesfag"  **og**
		- at kompetansemålsettene til læreplanen refererer til opplæringsfag som har egenskapen "for-aarstrinn" med verdien "vg3"

[Les mer om modulstrukturert opplæring og mer detaljert om FOV og VOV på HK-dir sine sider)](https://hkdir.no/voksenopplaering/modulstrukturert-opplaering-for-voksne/hva-er-modulstrukturert-opplaering).  


### Mål for opplæringen er at deltakeren/lærlingen skal kunne
I de "vanlige" læreplanene er det slik at kompetansemålene i hvert kompetansemålsett innledes med teksten "Mål for opplæringen er at _eleven_ skal kunne". Læreplaner for lærefag har innledningen "Mål for opplæringen er at _lærlingen_ skal kunne".

For de modulstrukturerte læreplanene vil den samme innledningen lyde "Mål for opplæringen er at _deltakeren_ skal kunne", med unntak av voksen-planer som er lærefag som også for disse vil bruke målgruppemarkeringen "_lærlingen_" i den samme frasen.

**Kode-eksempel (json for et tilfeldig kompetansemålsett):**
```json
{
    "kompetansemaal-ingress": {
        "tekst": [
            {
                "spraak": "default",
                "verdi": "Mål for opplæringen er at deltakeren skal kunne"
            },
            {
                "spraak": "nob",
                "verdi": "Mål for opplæringen er at deltakeren skal kunne"
            }
        ]
    }
}
```

### Kompetansemålsett vs Modul
Vi har ikke opprettet en egen type for moduler. Hver modul identifisers gjennom læreplanens 'kompetansemaalsett_lk20'. Med andre ord er modul i kontekst av en læreplan for voksne et kompetansemålsett, rent teknisk.

>Merk at kompetansemålsettets 'rekkefoelge' kun angir modulens rekkefølge i læreplandokumentet, og ikke hvilken rekkfølge modulene skal tas. ~~Vi har tidligere beskrevet at hvis modulene skal tas i en  bestemt rekkefølge, skulle dette angis gjennom en slags 'bygger-paa'-referanse mellom kompetansemålsettene. Dette er funksjonalitet som de faglige ansvarlige har meldt at de ikke ønsker. Dette er derfor lagt på is~~.

>Når vi først er inne på det med kompetansemålsett, så er det verdt å merke seg at `vurderingsordninger-kapittel` i læreplanen har fått to nye avsnitt:
- eksamen-deltaker
- modulvurdering

Disse kommer da i forlengelse av de allerede eksisterende:
- standpunkt
- eksamen-elev
- eksamen-privatist
- sluttvurdering

Hvilke av disse avsnittene som er med i en læreplan, kommer an på læreplanen, men det er kun voksen-planer som kan ha `eksamen-deltaker` og `modulvurdering`.

### Relasjon til vanlige LK20-planer
Målet for noen av disse læreplanene (særlig programfagene) er å gi deltakerne den samme kompetansen som for de som tar et "vanlig" løp på den delen av læreplanen som gjør deltakerne klare til å ta fagprøve (NB: Ikke vitnemål, men kun fagprøve). Derfor – når læreplangruppene utformer læreplanene for voksne, henter de kompetansemål fra "kilde-læreplanen". Dette vil komme til uttrykk gjennom egenskapen `opprinnelige-planer` i læreplanen, og egenskapen `hentet-fra` i voksen-planens kompetansemål. Det siste er da en enveis relasjon på kompetansemålnivå.

Disse relasjonene kan være nyttige ved utforming av hjelpe- og læremidler, for eksempel at deler av et læremiddel kan knyttes til flere læreplaner.

Det er verdt å merke seg at denne `hentet-fra`-relasjonen kun gjelder når begge kompetansemålene i relasjonen er helt like (lik tekst). Konseptuelt vil man likevel kunne finne omformuleringer, sammenslåtte eller "splittede" kompetansemål som i sum eller i prinsippet gir den samme kompetansen, men da er den tekniske relsjonen brutt. Et annet forbehold/forutsetning er at læreplanutviklerne har brukt vårt koblingsverktøy, og ikke opprettet nytt kompetansemål og "håndskrevet"/kopiert det likelydende kompetansemålet. Da vil ikke relasjonen vises.<br>
Se [[GREPF‐2041]] for detaljer. <br>
**Kodeeksempel:**<br>
```json
{
    "kode": "KM7654321",
    "hentet-fra": {
        "kode": "KM1234567",
        "uri": "http://psi.udir.no/kl06/KM1829",
        "url-data": "https://data.udir.no/kl06/v201906/kompetansemaal-lk20/KM123456",
        "tittel": "lytte til og forstå enkel og tydelig tale osv. osv...",
        "gyldighet": {
            "gyldig-fra": null,
            "gyldig-til": null
        },
        "id": "12f0aded-5ffa-4eff-988e-18940aa4f15f",
        " grep-type": "http://psi.udir.no/ontologi/kl06/kompetansemaal_lk20",
        "status": "https://data.udir.no/kl06/v201906/status/status_publisert"
    }
}
```
*fiktivt eksempel*

I tillegg vil vi få en 'opprinnelige-planer'-relasjon mellom en voksen-plan og en eller flere læreplaner som voksen-planen har kopiert kompetansemål fra. Se [[GREPF‐2096]] for detaljer.<br>
**Kodeeksempel, json:**<br>
```json
{
    "kode": "CBA03-01",
    "opprinnelig-plan": [
        {
            "kode": "ABC01-03",
            "uri": "http://psi.udir.no/kl06/ABC01-03",
            "url-data": "https://data.udir.no/kl06/v201906/laaereplaner-lk20/ABC01-03",
            "tittel": "Navnet på den opprinnelige læreplanen...",
            "gyldighet": {
                "gyldig-fra": null,
                "gyldig-til": null
            },
            "id": "12f0aded-5ffa-4eff-988e-18940aa4f15f",
            " grep-type": "http://psi.udir.no/ontologi/kl06/laereplan_lk20",
            "status": "https://data.udir.no/kl06/v201906/status/status_publisert"
        }
    ]
}
```
*fiktivt eksempel*