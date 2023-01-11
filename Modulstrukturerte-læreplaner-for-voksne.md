> **_Forbehold:_**<br>
> _Læreplanene som er beskrevet nedenfor er under arbeid, og skal ikke tas i bruk før høsten 2024. Derfor tar vi forbehold om endringer og vi vil oppdatere dette dokumentet i takt med hva vi vet til enhver tid fram til det foreligger en endelig løsning._

## Bakgrunn:
Fra høsten 2024 skal to nye læreplantyper kunne tas i bruk via Grep. Utviklingen av disse læreplanene er et samarbeid mellom Utdanningsdirektoratet (Udir) og Direktoratet for høyere utdanning og kompetanse (HK-dir).

Dette vil føre til at vi får en ny målgruppe for læreplaner, nemlig voksne. Beskrivelsen nedenfor viser hvordan disse planene skiller seg fra de "vanlige" læreplanene vi allerede har i Grep. Det vi i praksis gjør for å oppnå dette, er at vi foretar noen endringer på allerede eksisterende typer/klasser og properties/egenskaper, i tillegg til noen redaksjonelle tillegg for å skille dem fra læreplanene vi kjenner fra før. Dette medfører med andre ord ingen brudd i teknisk kontrakt – vi er altså fortsatt i v201906-versjonen av Grep.

## Beskrivelse:
### Identifisering av modulstruktrukturerte læreplaner:
De modulstrukturerte læreplanene vil være av grep-typen 'laereplan_lk20'. Målgruppen er identifisert gjennom læreplanens egenskap, 'merkelapp' med verdien "for voksenopplæring". Denne kan avvike noe i den endelige løsningen (f.eks at vi får en egen "HK-dir"-merkelapp).

De modulstrukturerte læreplanene omfatter
- Forberedende opplæring for voksne (FOV)
  - identifiseres gjennom læreplanens 'fagtype' "grunnskolefag"
- Videregåense opplæring for voksne (VOV)
  - identifiseres gjennom læreplanens 'fagtype' "fellesfag", "felles programfag" eller "valgfrie programfag"

Med andre ord vil disse læreplanene kunne identifiseres presist gjennom læreplanens 'merkelapp' i kombinasjon med dens 'fagtype'.

Når vi dykker ned i selve læreplanteksten kan kompetansemålsett for modulstrukturerte læreplaner for voksne identifiseres gjennom kompetansemålsettets egenskap 'kompetansemaal-ingress'/'tekst': "Mål for opplæringen er at <i>deltakeren</i> skal kunne" (i stedet for "<i>eleven</i>"/"<i>lærlingen</i>").

```json
  "kompetansemaal-ingress": {
    "tekst": [
      {
        "spraak": "default",
        "verdi": "Mål for opplæringen er at deltakeren skal kunne"
      },
```

### Modulstrukturering
Vi har ikke opprettet en egen type for moduler. Hver modul identifisers gjennom læreplanens 'kompetansemaalsett_lk20'. Med andre ord er modul i kontekst av en læreplan for voksne et kompetansemålsett.

Merk at kompetansemålsettets 'rekkefoelge' kun angir modulens rekkefølge i læreplandokumentet. Vi har en foreløpig plan for at hvis modulene skal tas i en bestemt rekkefølge, skal angis dette angis gjennom en 'bygger-paa'-referanse mellom kompetansemålsettene. Dette må vi teste litt ut internt før vi går for en endelig løsning.

### Relasjon til vanlige LK20-planer
Målet for disse læreplanene er å gi deltakerne den samme kompetansen som for de som tar et "vanlig" løp. Derfor er det naturlig at de voksne deltakerne møter de samme kompetansemålene, selv om kontekst og struktur vil avvike. Derfor – når læreplangruppene utformer læreplanene for voksne, henter de kompetansemål fra de læreplanene som gir den samme kompetansen, og dette vil komme til uttrykk gjennom en 'hentet-fra'-relajon fra voksen-planens kompetansemål til det opprinnelige kompetansemålet i kilde-læreplanen. Dette er da en enveis relasjon på kompetansemålnivå.

Disse relasjonene kan være nyttige ved utforming av hjelpe- og læremidler, for eksempel at deler av et læremiddel kan knyttes til flere læreplaner.

**Begrensning og forbehold:**<br>
Denne relasjonen gjelder kun når begge kompetansemålene i relasjonen er helt like (lik tekst). Konseptuelt vil man likevel kunne finne omformuleringer, sammenslåtte eller "splittede" kompetansemål som i sum eller i prinsippet gir den samme kompetansen, men da er den tekniske relsjonen brutt. Et annet forbehold/forutsetning er at læreplanutviklerne har brukt vårt koblingsverktøy, og ikke opprettet nytt kompetansemål og "håndskrevet" det likelydende kompetansemålet. Da vil ikke relasjonen vises.