> Denne siden er en del av [[Liste over properties/egenskaper i Grep|liste_properties]]

# "bygger-paa-fag"

### Definisjon, "bygger-paa-fag" | Definition, "based-on-subject(s)"
-  @nob: "bygger-paa-fag": _Egenskap for fagkode og opplæringsfag for å angi hvilken av samme type som dette elementet bygger på_
- @eng: "based-on-subject(s)": _Property for  "fagkode" (subject code) and "opplaeringsfag" (teaching subject) to specify on which of the same type this specific item is based_

##### Egenskap for:
- opplaeringsfag
- fagkode

<a name="eksempel_json"></a>
##### Eksempel, json:
Eksempelet nedenfor er hentet fra fagkoden <a href="https://data.udir.no/kl06/v201906/fagkoder/DAN2011">DAN2011</a>.
```json
"bygger-paa-fag": [
    {
        "kode": "DAN2001",
        "uri": "http://psi.udir.no/kl06/DAN2001",
        "url-data": "https://data.udir.no/kl06/v201906/fagkoder/DAN2001",
        "tittel": "Grunntrening i dans 1",
        "gyldighet": {
            "gyldig-fra": null,
            "gyldig-til": null
        },
        "id": "uuid:e72c82a8-d544-4484-b9e6-5eabaeacd00a",
        "grep-type": "http://psi.udir.no/ontologi/kl06/fagkode",
        "status": "https://data.udir.no/kl06/v201906/status/status_publisert"
    },
    {
        "kode": "DAN2010",
        "uri": "http://psi.udir.no/kl06/DAN2010",
        "url-data": "https://data.udir.no/kl06/v201906/fagkoder/DAN2010",
        "tittel": "Grunntrening i dans 1",
        "gyldighet": {
            "gyldig-fra": null,
            "gyldig-til": null
        },
        "id": "uuid:91bde60c-645b-47b4-bbd5-35ba01f34e07",
        "grep-type": "http://psi.udir.no/ontologi/kl06/fagkode",
        "status": "https://data.udir.no/kl06/v201906/status/status_publisert"
    }
],
```
##### URI for "bygger-paa-fag"</del> som attributt i json-ld/RDF/SPARQL
https://psi.udir.no/ontologi/kl06/bygger-paa-fag


##### Datatype for verdier
Array av objekter


##### Liste over forekomster av "bygger-paa-fag"
<a href="https://sparql-beta-data.udir.no/sparql?name=&infer=true&sameAs=true&query=PREFIX%20u%3A%20%3Chttp%3A%2F%2Fpsi.udir.no%2Fontologi%2Fkl06%2F%3E%0APREFIX%20st%3A%20%3Chttps%3A%2F%2Fbeta-grep4-rest.azurewebsites.net%2Fkl06%2Fv201906%2Fstatus%2Fstatus_%3E%0Aselect%20%3FfagkodeEllerOpplFag%20%3Ftittel%20%3Ftype%20%3Ffagtype%20%3FbyggerPaa%20%3Fmerkelapp%20%3FtilhoererLaereplan%20where%20%7B%20%0A%09%3FfagkodeEllerOpplFag%20u%3Abygger-paa-fag%20%3FbyggerPaa%20%3B%0A%20%20%20%20%20%20%20u%3Astatus%20st%3Apublisert%20%3B%20%23%20gir%20kun%20publiserte%0A%20%20%20%20%20%20%20u%3Atittel%20%3Ftittel%20%3B%0A%20%20%20%20%20%20%20u%3Agrep-type%20%3Ftype%20.%0A%20%20%20%20OPTIONAL%20%7B%20%3FfagkodeEllerOpplFag%20u%3Afagtype%20%3Ffagtype%20%7D%0A%20%20%20%20OPTIONAL%20%7B%20%3FfagkodeEllerOpplFag%20u%3Amerkelapper%2Fu%3Atittel%20%3Fmerkelapp%20FILTER%20(lang(%3Fmerkelapp)%20%3D%20%22default%22)%20%7D%0A%20%20%20%20OPTIONAL%20%7B%20%3FfagkodeEllerOpplFag%20u%3Alaereplan-referanse%20%3FtilhoererLaereplan%7D%0A%20%20%20%20OPTIONAL%20%7B%20%3FfagkodeEllerOpplFag%20u%3Aopplaeringsfag%2Fu%3Alaereplan-referanse%20%3FtilhoererLaereplan%7D%0A%20%20%20%20FILTER%20(lang(%3Ftittel)%20%3D%20%22default%22)%0A%23%20Husk%3A%20Grep%20har%20ikke%20l%C3%A6replaner%20for%20privatskoler%0A%7D%20%0A">Denne sparql-spørringen gir en liste over fagkoder og opplærignsfag som har "bygger-paa-fag"</a>, pluss litt ekstra informasjon.