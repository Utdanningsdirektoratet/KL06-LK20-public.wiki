> Denne siden er en del av [[Liste over properties/egenskaper i Grep|liste_properties]]
> 
> Se også "[[erstatter|property_erstatter]]"

# "erstattes-av"

### Definisjon, "erstattes-av" | Definition, "replaces-by"
-  @nob: "erstattes-av": _Egenskap for flere typer elementer for å angi hvilke(t) element(er) som erstatter dette elementet_
- @eng: "replaces-by": _Property for several types of elements to specify which element(s) replaces this element_

##### Egenskap for:
- fagkode
- laereplan
- laereplan_lk20
- opplaeringsfag
- programomraade
- utdanningsprogram

<a name="eksempel_json"></a>
##### Eksempel, json:
Eksempelet nedenfor er hentet fra læreplanen <a href="https://data.udir.no/kl06/v201906/laereplaner/NOR1-05">NOR01-06</a>.
```json
"erstattes-av": [
    {
        "kode": "NOR01-06",
        "uri": "http://psi.udir.no/kl06/NOR01-06",
        "url-data": "https://data.udir.no/kl06/v201906/laereplaner-lk20/NOR01-06",
        "tittel": "Læreplan i norsk",
        "gyldighet": {
            "gyldig-fra": null,
            "gyldig-til": null
        },
        "id": "c4c70d0a-8c21-49f4-9298-7113231bb8e2",
        "grep-type": "http://psi.udir.no/ontologi/kl06/laereplan_lk20",
        "status": "https://data.udir.no/kl06/v201906/status/status_publisert"
    }
],
```


##### URI for "erstattes-av"</del> som attributt i json-ld/RDF/SPARQL
https://psi.udir.no/ontologi/kl06/erstattes-av


##### Datatype for verdier
Array av objekter


### Verdt å merke seg om "erstattes-av"
I <a href="#eksempel_json">json-eksempelet</a> over, ser vi at en "laereplan" (LK06) kan erstatts av en "laereplan_lk20", som i datamodellen er to ulike typer, selv om vi omtaler dem generelt som "læreplaner". En slik erattes-av-rolle mellom typer er kun mulig mellom de to læreplan-typene, og kun én retning; en "laereplan_LK20" kan ikke erstattes av en "laereplan (LK06).

> En liten anekdote om forrige avsnitt:<br> Vi har på tegneblokka å utvikle en ontologi som gjør at vi kan behandle "laereplan_lk20" og "laereplan" (LK06) overordnet som det samme konseptet "læreplan", f.eks. ved å opprette en URI "på rot" i Udirs ontologi-domene; f.eks. http://psi.udir.no/ontologi/laereplan (som ved hjelp av egenskapen <a href="http://www.w3.org/2004/02/skos/core#narrower">"SKOS:narrower"</a> peker på hhv. http://psi.udir.no/ontologi/kl06/laereplan og http://psi.udir.no/ontologi/kl06/laereplan_lk20). Se på dette som et tidlig hint. Vi vil skrive mer om temaet når vi har kommet lenger i arbeidet.