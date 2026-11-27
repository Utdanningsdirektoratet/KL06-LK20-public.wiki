> Denne siden er en del av [[Liste over properties/egenskaper i Grep|liste_properties]]

# "yrkestittel"

### Definisjon, "yrkestittel" | Definition, "professional-title"
-  @nob: "yrkestittel": _yrkestittel et programområde fører til_
- @eng: "professional-title": _occupational title that a programme area leads to_


**Merknad:** Dette er en egenskap (ikke en type i Grep). Den finnes på programområder som fører til en yrkestittel, i hovedsak programområder på vg3, og er et språkversjonert tekstfelt (ikke en referanse til et eget objekt). Ikke alle programområder har den. Per 2026-11-27 har 310 av 498 programområder en yrkestittel (305 på vg3 og 5 på «opplæring i bedrift»), fordelt på 246 ulike yrkestitler. Av disse er 202 publiserte og 108 utgåtte programområder.

**Note:** This is a property (not a type in Grep). It is found on programme areas that lead to an occupational title, mainly programme areas at vg3, and is a language-versioned text field (not a reference to a separate object). Not every programme area has it. The values are in practice only available in Norwegian (`default` and `nob`); English titles are not provided.

##### Egenskap for:
- programomraade

<a name="eksempel_json"></a>
##### Eksempel, json:
Eksempelet nedenfor er hentet fra programområdet <a href="https://data.udir.no/kl06/v201906/programomraader/BABAN3----">BABAN3----</a> (Banemontørfaget).
```json
"yrkestittel": [
    {
        "spraak": "default",
        "verdi": "Banemontør"
    },
    {
        "spraak": "nob",
        "verdi": "Banemontør"
    }
]
```

##### URI for "yrkestittel" som attributt i json-ld/RDF/SPARQL
https://psi.udir.no/ontologi/kl06/yrkestittel


##### Datatype for verdier
Array av [[språkversjonerte tekstobjekter|Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst]]

I json-ld/RDF/SPARQL er verdiene språkmerkede tekster (`rdf:langString`), og du filtrerer på språk i spørringen, se [[Om språk i Grep]].

##### SPARQL-eksempel
Alle ulike yrkestitler (på språket `default`). Per 2026-11-27 gir spørringen 246 treff:
```sparql
PREFIX d: <http://psi.udir.no/kl06/>
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT DISTINCT ?yrkestittel WHERE {
  ?programomraade u:yrkestittel ?yrkestittel .
  FILTER(LANG(?yrkestittel)="default")
}
```
