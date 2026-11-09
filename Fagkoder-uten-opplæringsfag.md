# Fagkoder uten opplæringsfag

De fleste fagkoder i Grep er koblet til ett eller flere **opplæringsfag**, og opplæringsfaget peker videre til en **læreplan**. Det er denne kjeden man følger for å finne læreplanen til en fagkode:

*fagkode → opplæringsfag → læreplan*

Omtrent 1 000 av rundt 6 600 fagkoder har likevel ingen opplæringsfag. For dem gir oppslag via opplæringsfag ingen læreplan. Det er som regel ikke en feil. Disse fagkodene finnes fordi noe administrativt trenger en kode, for eksempel vitnemål, eksamen eller inntak, men det finnes ingen nasjonal læreplan i Grep å koble dem til.

## Hvilke fagkoder gjelder det?

| Gruppe | Antall | Hvorfor ingen opplæringsfag |
|---|---|---|
| **Privatskolekoder** (merkelapp *for privatskoler*, også *for Montessori*, *for Steiner* og *for Den tyske skole*) | ca. 700 | Udir forvalter fagkoder for privatskoler, men ikke privatskolenes læreplaner. Læreplanene finnes derfor ikke i Grep. |
| **Uspesifisert programfag** (UPF-koder) | ca. 145 | Plassholdere uten eget innhold |
| **Forsøk** og **forsøk med voksenopplæring** (merkelapp *forsøk* eller *for voksenopplæring*) | ca. 140 | Fag i forsøk som er tidsavgrenset, vanligvis modulbasert opplæring for voksne. Forklaringen står i tilleggsopplysningene. |
| **Andre** | ca. 20 | Se nedenfor |

Gruppen *andre* består for det meste av:

- **Fysisk aktivitet** (FAK0005–FAK0007). Fysisk aktivitet er regulert i forskrift til opplæringsloven og er ikke et fag med læreplan.
- **Privatisteksamener etter annet regelverk**, for eksempel luftfartøysystemer etter Part-66 (FLY4001, FLY4002).
- **Utgåtte overgangsordninger og føringskoder**, for eksempel norsk som andrespråk fra overgangen fra Reform 94 og prosjekt til fordypning for privatister.

Som regel står forklaringen i fagkodens **tilleggsopplysninger**.

## Hvordan håndtere dette i egne løsninger

- Ikke anta at alle fagkoder har en læreplan. Koden din må tåle at listen over opplæringsfag er tom.
- Bruk merkelappene og fagtypen til å forstå hvorfor læreplanen mangler. Skal løsningen bare omfatte offentlige skoler, kan du filtrere bort fagkodene som er merket *for privatskoler*.
- Vis gjerne tilleggsopplysningene til brukeren når en fagkode mangler læreplan.

### Eksempel i SPARQL

Hvis læreplanmønsteret er påkrevd i spørringen, forsvinner hele fagkoden når den ikke har opplæringsfag. Med `OPTIONAL` får du fortsatt fagkoden, bare med tomme læreplanfelter:

```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
SELECT DISTINCT ?kode ?tittel ?lpkode WHERE {
  d:FSPMO23 u:kode ?kode ; u:tittel ?tittel .
  FILTER (lang(?tittel) = "default")
  OPTIONAL {
    d:FSPMO23 u:opplaeringsfag/u:laereplan-referanse/u:kode ?lpkode
  }
}
```

Denne spørringen viser hvordan fagkodene uten opplæringsfag fordeler seg på merkelapper og fagtyper:

```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
SELECT ?merkelapper ?fagtype (COUNT(?s) AS ?antall) (SAMPLE(?kode) AS ?eksempel) WHERE {
  {
    SELECT ?s (GROUP_CONCAT(DISTINCT STRAFTER(STR(?m), STR(d:)); separator=", ") AS ?merkelapper) WHERE {
      ?s a u:fagkode .
      FILTER NOT EXISTS { ?s u:opplaeringsfag [] }
      OPTIONAL { ?s u:merkelapper ?m }
    } GROUP BY ?s
  }
  ?s u:fagtype ?fagtype ; u:kode ?kode .
} GROUP BY ?merkelapper ?fagtype
ORDER BY DESC(?antall)
```

*Tallene er fra november 2026 og kan endre seg over tid.*
