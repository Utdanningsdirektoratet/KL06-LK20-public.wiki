> Denne siden er en del av [[Liste over properties/egenskaper i Grep|liste_properties]]

# "bygger-paa-programomraade"

### Definisjon, "bygger-paa-programomraade" | Definition, "based-on-programme-area"
-  @nob: "bygger-paa-programomraade": _Egenskap for programområde som angir hvilke(t) programområde(r) programområdet bygger på_
- @eng: "based-on-programme-area": _Property for "programomraade" (programme area) indicating what/which programme area(s) the programme area is based_

##### Egenskap for:
- programomraade

<a name="eksempel_json"></a>
##### Eksempel, json:
Eksempelet nedenfor er hentet fra programområdet <a href="https://data.udir.no/kl06/v201906/fagkoder/DAN2011">DAN2011</a>.
```json


```
##### URI for "bygger-paa-programomraade"</del> som attributt i json-ld/RDF/SPARQL
https://psi.udir.no/ontologi/kl06/bygger-paa-programomraade


##### Datatype for verdier
Array av objekter


##### Liste over forekomster av "bygger-paa-programomraade"
<a href="https://sparql-beta-data.udir.no/sparql?name=&infer=true&sameAs=true&query=PREFIX%20u%3A%20%3Chttp%3A%2F%2Fpsi.udir.no%2Fontologi%2Fkl06%2F%3E%0APREFIX%20st%3A%20%3Chttps%3A%2F%2Fbeta-grep4-rest.azurewebsites.net%2Fkl06%2Fv201906%2Fstatus%2Fstatus_%3E%0Aselect%20%3Fpo%20%3FtrinnA%20%3Ftittel%20%3FbyggerPaa%20%3FtrinnB%20%3FbpTittel%20where%20%7B%20%0A%09%3Fpo%20u%3Abygger-paa-programomraade%20%3FbyggerPaa%20%3B%0A%20%20%20%20%20%20%20u%3Astatus%20st%3Apublisert%20%3B%20%23%20gir%20kun%20publiserte%0A%20%20%20%20%20%20%20u%3Aaarstrinn%20%3FtrinnA%20%3B%0A%20%20%20%20%20%20%20u%3Atittel%20%3Ftittel%20.%0A%20%20%20%20%3FbyggerPaa%20u%3Atittel%20%3FbpTittel%20%3B%0A%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20u%3Aaarstrinn%20%3FtrinnB%20.%0A%20%20%20%20FILTER%20(lang(%3Ftittel)%20%3D%20%22default%22)%0A%20%20%20%20FILTER%20(lang(%3FbpTittel)%20%3D%20%22default%22)%0A%23%20Husk%3A%20Grep%20har%20ikke%20l%C3%A6replaner%20for%20privatskoler%0A%7D%0AORDER%20BY%20%3Fpo">Denne sparql-spørringen gir en liste over programområder som har "bygger-paa-programomraade"</a>, pluss informasjon om bygger-på-objektet