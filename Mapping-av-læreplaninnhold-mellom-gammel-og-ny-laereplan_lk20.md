> Denne siden var en del av siden [[Videreutvikling]], men erstattes av [[GREPF-1649]]<br>
> **Vår ref.:** GREPF-1180 (Epic)<br>


Når man lager en revisjon av en læreplan (av LK20-typen), kan det være at mye av innholdet skal videreføres. Vi har ikke etter innføringen av LK20, fagfornyelsen gjenbruk av kompetansemål, så for å hjelpe brukerne våre – spesielt innholdsleverandører som lager læremidler, men også lærere som lager egne opplegg – så bør vi hjelpe dem med å merke kompetanse som videreføres.
Dette vil typisk være kompetansemål som har eksakt ordlyd som kompetansemål i forrige revisjon, eller om har svært lik ordlyd (fagansvarlig må være endelig dommer her).

Dette blir en ny kobling som går mellom revisjoner av læreplaner. Det er mulig det bør være en sammenheng mellom "erstatter" på læreplannivå og hvilke planer/kompetansemål som denne erstatter/samme som-koblingen mellom kompetansemål kan kobles på.

## Løsningsforslag:
I lista nedenfor har vi utelatt "interne" oppgaver, kun ting som kan ha betydning for våre eksterne datakonsumenter.
1. Arbeidsflyt baserer seg på at man på en eksisterende læreplan velger å opprette en ny revisjon av læreplanen.
    - Innholdet kopieres over til en ny læreplan
    - ta med all støtte, fjern kommentarer/historikk
1. Teknisk LPU (Læreplanutvikleren)-redigering
    - alle kompetansemål i ny plan får en property som peker tilbake på kompetansemålet den er en kopi av [[GREPF-1647]]
    - Ved redigering av kompetansemålet brytes lenken automatisk. [[GREPF-1648]]
    - Lenken (til forrige revisjon) skal være skjør på tekst, men robust på kontekst [[GREPF-1648]]:
        - Endring av tekst bryter lenken - målgruppen er de som trenger nøyaktig lik tekst
        - Endring av rekkefølge er greit (f.eks. fjernes et kompetansemål som ligger før, det er uproblematisk).
        - Endring av kompetansemålsett er greit (dersom det innføres) - det nye kompetansemålet er jo allerede i et annet kompetansemålsett, og det kan være at det må flyttes redaksjonelt.
        - Endringer i forklaringer, koblinger mot KE, andre KM, TT, GRF og annen støtte påvirker ikke lenken.
1. Hvordan dette skal fremstå for eksterne datakonsumenter: [[GREPF-1649]]
    - Property-navn for lenke: "gjenbruk-av"