> Denne siden er en del av [[Liste over properties/egenskaper i Grep|liste_properties]]
> 
> Se også "[[erstattes-av|property_erstattes-av]]"

# "erstatter"

### Definisjon, "erstatter" | Definition, "replaces"
-  @nob: "erstatter": _Egenskap for flere typer elementer for å angi hvilke(t) element(er) dette elementet erstatter_
- @eng: "replaces": _Property for several types of elements to specify which element(s) this element replaces_

##### Egenskap for:
- fagkode
- laereplan
- laereplan_lk20
- opplaeringsfag
- programomraade
- utdanningsprogram

<a name="eksempel_json"></a>
##### Eksempel, json:
Eksempelet nedenfor er hentet fra læreplanen <a href="https://data.udir.no/kl06/v201906/laereplaner-lk20/NOR01-06">NOR01-06</a>.
```json
"erstatter": [
    {
        "kode": "NOR1-05",
        "uri": "http://psi.udir.no/kl06/NOR1-05",
        "url-data": "https://data.udir.no/kl06/v201906/laereplaner/NOR1-05",
        "tittel": "Læreplan i norsk",
        "gyldighet": {
            "gyldig-fra": null,
            "gyldig-til": null
        },
        "id": "uuid:417043f1-45bb-479f-8dd1-d85e97ab2ce1",
        "grep-type": "http://psi.udir.no/ontologi/kl06/laereplan",
        "status": "https://data.udir.no/kl06/v201906/status/status_publisert"
    }
],
```


##### URI for "erstatter"</del> som attributt i json-ld/RDF/SPARQL
https://psi.udir.no/ontologi/kl06/erstatter


##### Datatype for verdier
Array av objekter


### Verdt å merke seg om "erstatter"
I <a href="#eksempel_json">json-eksempelet</a> over, ser vi at en "laereplan_lk20" kan erstatte en "laereplan" (LK06), som i datamodellen er to ulike typer, selv om vi omtaler dem generelt som "læreplaner". En slik eratter-rolle mellom typer er kun mulig mellom de to læreplan-typene, og kun én retning; en "laereplan (LK06) kan ikke erstatte en "laereplan_LK20".

> En liten anekdote om forrige avsnitt:<br> Vi har på tegneblokka å utvikle en ontologi som gjør at vi kan behandle "laereplan_lk20" og "laereplan" (LK06) overordnet som det samme konseptet "læreplan", f.eks. ved å opprette en URI "på rot" i Udirs ontologi-domene; f.eks. http://psi.udir.no/ontologi/laereplan (som ved hjelp av egenskapen <a href="http://www.w3.org/2004/02/skos/core#narrower">"SKOS:narrower"</a> peker på hhv. http://psi.udir.no/ontologi/kl06/laereplan og http://psi.udir.no/ontologi/kl06/laereplan_lk20). Se på dette som et tidlig hint. Vi vil skrive mer om temaet når vi har kommet lenger i arbeidet.