> Denne siden er en del av [[Liste over properties/egenskaper i Grep|liste_properties]]

# "beskrivelse"

## Definisjon, "beskrivelse" | Definition, "disclosures"
-  @nob: "beskrivelse": _beskrivelse av en ressurs, ofte som enkel HTML-streng_
- @eng: "disclosures": _description of a resource, often as a simple HTML string_


**Merknad:** For hovedområder, programfag og kjerneelementer er det teksten i læreplanen, for verb og ordforklaringer forklaringen, og for kodeverdier som sensur og oppgave navnet.
##### Egenskap for:
- programfag
- hovedomraade
- kjerneelement_lk20
- verb_lk20
- ordforklaring_lk20

<a name="eksempel_json"></a>
##### Eksempel, json:
Eksempelet nedenfor er hentet fra verbet <a href="https://data.udir.no/kl06/v201906/verb-lk20/VERB23">VERB23</a>.
```json
"beskrivelse": [
    {
        "spraak": "default",
        "verdi": "<p>Å lytte vil si å sanse, oppfatte og gi mening til noe som blir uttrykt auditivt, visuelt eller taktil i muntlig samhandling med andre, enten i direkte kommunikasjon eller gjennom digitale medier.</p>"
    },
    {
        "spraak": "eng",
        "verdi": "<p>Listening means to sense, notice and apply meaning to expressions made auditorily, visually, tactilely or in oral communication with others, either in direct communcation or through digital media.</p>"
    },
    {
        "spraak": "nob",
        "verdi": "<p>Å lytte vil si å sanse, oppfatte og gi mening til noe som blir uttrykt auditivt, visuelt eller taktil i muntlig samhandling med andre, enten i direkte kommunikasjon eller gjennom digitale medier.</p>"
    }
],
```
##### URI for beskrivelse som attributt i json-ld/RDF/SPARQL
https://psi.udir.no/ontologi/kl06/beskrivelse

##### Datatype for verdier
Array av språkversjonerte objekter