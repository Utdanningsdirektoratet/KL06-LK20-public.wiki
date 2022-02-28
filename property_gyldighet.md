> Denne siden er en del av [[Ordliste]] og [[Liste over properties/egenskaper i Grep|liste_properties]]
## Definisjon, gyldighet og gyldighetsperiode | Definition, validity period
-  @nob: "gyldighet"/"gyldighetsperiode": _Attributt for flere typer og elementer i typer for å angi når elementet er gyldig_
- @eng: "validity"/"validity-period": _Attribute for several classes and elements in classes to specify the period the element is valid_

###### Innhold:
- <a href="#gyldighet">gyldighet" (med undeliggende objekter, "gyldig-fra"/"gyldig-til")</a>
   - <a href="#gyldighet_eksempel_json">Eksempel, json</a>
   - <a href="#gyldighet_oversikt">oversikt over typer (og underliggende objekter)</a>
- <a href="#gyldighetsperiode">"gyldighetsperiode" (med undeliggende objekter, "gyldig-fra" og "gyldig-til")</a>
   - <a href="#gyldighetsperiode_eksempel">Eksempel, json</a>
   - <a href="#gyldighetsperiode_oversikt">oversikt over typer med "gyldighetsperiode</a>


<a name="gyldighet"></a>

### "gyldighet" (med undeliggende objekter, "gyldig-fra"/"gyldig-til")
Liste over grep-typer som har egenskapen gyldighet, med punktliste over egenskaper (json-objekter) der gyldighet er med (og om gyldig-fra/til har verdien "null" eller om datoer er fylt ut.

Dette med at datoer ikke alltid er fylt ut og har vedien "null", betyr ikke at referansen, koblingen eller objektet ikke er gyldig. Bruk heller attributtet "[[status|property_status]]" til å fastslå gyldighet.

I de tilfellene der gyldig-fra har en dato-verdi, gir datoen mening. I flere tilfeller har "gyldig-fra" en dato, samtidig med at "gyldig-til" vedien er "null". Det betyr bare at gyldig-fra-dato er satt, mens vi ikke ennå har informasjon om når elementet eller koblingen opphører å være gyldig. Også her er det viktig å se dette i kombinasjon med involverte elementers "[[status|property_status]]"-attributter.

<a name="gyldighet_eksempel_json"></a>
#### Eksempel, json
Eksempelet nedenfor er hentet fra kompetansemålet (LK20) <a href="https://data.udir.no/kl06/v201906/kompetansemaal-lk20/KM10">KM10</a>
```json
{
"tilknyttede-kjerneelementer": [
    {
        "referanse": {
            "kode": "KE2",
            "uri": "http://psi.udir.no/kl06/KE2",
            "url-data": "https://data.udir.no/kl06/v201906/kjerneelementer-lk20/KE2",
            "tittel": "Språklæring",
            "gyldighet": {
                "gyldig-fra": null,
                "gyldig-til": null
                },
            "id": "2101ff18-322c-4caf-b804-7a7a3688a9aa",
            "grep-type": "http://psi.udir.no/ontologi/kl06/kjerneelement_lk20",
            "status": "https://data.udir.no/kl06/v201906/status/status_publisert"
            },
            "forklaring": []
            }
],
```
som er gjengitt som 
- kompetansemaal_lk20
   - tilknyttede-kjerneelementer/referanse, null

i lista nedenfor.

<a name="gyldighet_oversikt"></a>
##### Her er oversikten:
- fagtype
   - opplaeringsnivaa, null
- fagomraade
   - fagkategori, null
- hovedomraade
   - underliggende-hovedomraader, null
- kjerneelement_lk20
   - tilhoerer-laereplan, null
- kompetansemaal
   - laereplan-referanser, null
      - tilhoerende-kompetansemaalsett, null
- kompetansemaal_lk20
   - tilknyttede-kjerneelementer/referanse, null
   - tilknyttede-grunnleggende-ferdigheter, null
   - bygger-paa/referanse, null
   - tilhoerer-kompetansemaalsett, null
   - tilhoerer-laereplan, null
- kompetansemaalsett
   - etter-fag, datoer
   - programfag, null
   - kompetansemaal, null
   - kompetansemaal/tilhoerer-hovedomraade, null
   - tilhoerer-laereplan, null
   - benyttes-paa-aarstrinn, null
   - etter-aarstrinn, null
- kompetansemaalsett_lk20,
   - kompetansemaal, null
   - etter-fag, dato
   - benyttes-paa-aarstrinn, dato
   - etter-aarstrinn, dato
   - tilhoerer-laereplan, null
- laereplan
   - fagtype, null
   - tilgjengelige-spraak, null
   - opplaeringsnivaa, null
   - erstatter, null
   - erstattes-av, null
   - merkelapper, null
- laereplan_lk20
   - fagtype, null
   - tilgjengelige-spraak, null
   - opplaeringsnivaa, null
   - erstatter, null
   - erstattes-av, null
   - ordforklaring, null
   - merkelapper, null
   - kjerneelementer, null
   - tverrfaglige-temaer/referanse, null
   - grunnleggende-ferdigheter/referanse, null
   - kompetansemaalsett, null
- merkelapp
   - tilknyttede-fag, null
   - tilknyttede-laereplaner, null
- merknad
   - opplaeringsnivaa, null
- opplaeringsfag
   - merkelapper, null
   - programomraader-referanse, dato
   - laereplan-referanse, dato
   - laereplan-referanse/tilhoerende-kompetansemaalsett, dato
   - fagkode-referanser, dato
   - fagomraade-referanser, null
   - fagtype, null
   - opplaeringsnivaa, null
   - bygger-paa-fag, null
   - for-aarstrinn, null
   - erstatter, null
   - erstattes-av, null
- ordforklaring_lk20
   - tilhoerer-laereplan, null
- programfag
   - underliggende-hovedomraader, null
- programomraade
   - merkelapper, null
   - utdanningsprogram-referanse, null
   - aarstrinn, null
   - bygger-paa-programomraade, null
   - erstatter, null
   - erstattes-av, null
- tidligere-navn
   - tidligere-navn-for, dato (alltid begge)
- utdanningsprogram
   - erstatter, null
   - erstattes-av, null
- verb_lk20
   - tilhoerer-laereplan, null

<a name="gyldighetsperiode"></a>
### "gyldighetsperiode" (med undeliggende objekter, "gyldig-fra" og "gyldig-til")
Beskrivelsen til attributtet "gyldighetsperiode" er den samme for "gyldighet" over, men er i motsetning til "gyldighet" knyttet direkte til grep-typer, og ikke underliggende objekter eller referanser.

I tillegg er denne attributten strukturert på en annen måte enn "gyldighet" ved at objektet også har overskrifter og tekstelementer som i eksempelet nedenfor:
<a name="gyldighetsperiode_eksempel"></a>
```json
"gyldighetsperiode": {
    "gyldig-fra": {
        "overskrift": [
            {
                "spraak": "default",
                "verdi": "Gjelder fra <>"
                },
                {"spraak": "nob", "verdi": "Gjelder fra <>"},
                {"spraak": "eng", "verdi": "Valid from"},
                {"spraak": "sme", "verdi": "Gusto <> rájes"},
                {"spraak": "sma", "verdi": "Faamosne <> raejeste"},
                {"spraak": "smj", "verdi": "Fámon <> rájes"},
                {"spraak": "nno", "verdi": "Gjeld frå <>"}
        ],
        "dato": "2020-08-01T00:00:00"
        },
    "gyldig-til": {
        "overskrift": [osv...],
        "dato": null
}
```
Dette er fordi disse elementene forekommer tekst, og "<>" angir hvor datoen skal plasseres i tekst for de ulike språkene.

<a name="gyldighetsperiode_oversikt"></a>
##### Disse grep-typene har attributtet "gyldighetsperiode":
   - laereplan
   - laereplan_lk20
   - merknad