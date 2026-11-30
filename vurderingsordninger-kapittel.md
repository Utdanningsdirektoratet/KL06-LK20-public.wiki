> For English, see [[The examination and assessment chapter|engvurderingsordninger-kapittel]]

# Vurderingsordninger-kapittel i laereplan_lk20

## Definisjon | Definition
- @nob: "vurderingsordninger-kapittel": _egenskap for læreplan (LK20) som inneholder kapittelet «Vurderingsordning», fordelt på egne deler (blant annet standpunktvurdering, eksamen for elever og eksamen for privatister)_
- @eng: "examination-and-assessment-chapter": _property of curriculum (LK20) that holds the chapter "Vurderingsordning" (examination and assessment), divided into separate parts (including overall achievement grade, examination for pupils and examination for external candidates)_
---
> Oppsummering:<br>- Ikke bruk "vurderingsordning-kapittel", bruk heller "vurderingsordninger-kapittel" i denne versjonen av Grep (v201906)<br>- "vurderingsordning-kapittel" forsvinner ved neste versjon av Grep<br>- Ved neste versjon av Grep kan det hende vi restrukturerer hele dette kapittelet

> Se også tilsvarende artikkel i [SPARQL-wikien](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/vurderingsordninger-kapittel)

Dette dokumentet beskriver hvordan kapittelet under overskriften "Vurderingsordning" i læreplanen er løst i Grep, og for å gå rett på sak – det er to egenskaper for grep-typen laereplan_lk20 som handler om dette:
- "vurderingsordninger-kapittel" og 
- "vurderingsordning-kapittel" (det gamle kapittelet, som i dag alltid er tomt)

![image](https://raw.githubusercontent.com/wiki/Utdanningsdirektoratet/KL06-LK20-public/bilder/vurderingsordninger-kapittel_1.png)<br>
_Utsnitt av kapittelet i læreplanen_

Da de første læreplanene ble skrevet, ble hele dette kapittelet samlet i ett tekstobjekt, knyttet til egenskapen "vurderingsordning-kapittel". Senere ble læreplanforvalterne instruert til å fordele denne teksten over i den nye egenskapen "vurderingsordninger-kapittel". Dette i hovedsak for å tilfredsstille WCAG-krav for overskrifter som "standpunktvurdering", "Eksamen for elever" og "Eksamen for privatister".

Vi kunne legge til den nye egenskapen "vurderingsordninger-kapittel" uten å bryte kontrakt (Grep-versjon), men vi kunne ikke slette "vurderingsordning-kapittel".  Derfor er begge disse egenskapene fortsatt til stede i REST-APIet, men det er bare "vurderingsordninger-kapittel" som har data. Ved neste versjon av Grep (neste etter v201906) kan det hende vi restrukturerer hele dette kapittelet.

## I REST (JSON)
- `vurderingsordninger-kapittel` er et objekt med `overskrift` og en liste `vurderingsordninger`. Hver del i listen har sin egen `overskrift` og `beskrivelse` (for eksempel standpunktvurdering, eksamen for elever og eksamen for privatister).
- `vurderingsordning-kapittel` finnes fortsatt som felt på alle LK20-læreplaner, men verdien er alltid `null`. (Tidligere hadde de fleste planene data i begge feltene, og bare planer fastsatt etter mars 2021 manglet data i det gamle. Det er ikke lenger tilfellet.)

## I RDF/SPARQL (JSON-LD)
Når JSON-LD blir flatet ut, blir ingen av kapitlene egne noder. Teksten i hver del av `vurderingsordninger-kapittel` blir i stedet en egen egenskap direkte på læreplanen:

| Egenskap | Del av kapittelet |
|---|---|
| `u:vurderingsordning-standpunkt` | standpunktvurdering |
| `u:vurderingsordning-eksamen-elev` | eksamen for elever |
| `u:vurderingsordning-eksamen-privatist` | eksamen for privatister |
| `u:vurderingsordning-eksamen-deltaker` | eksamen for deltakere (opplæring for voksne) |
| `u:vurderingsordning-sluttvurdering` | sluttvurdering |
| `u:vurderingsordning-modulvurdering` | modulvurdering |

Overskriftene (for kapittelet og for hver del) blir ikke med i RDF. Det gamle kapittelet har ingen motpart i RDF: `u:vurderingsordning` finnes verken i ontologien eller i dataene.

Denne spørringen viser hvilke deler en læreplan har, her NOR01-08:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?egenskap ?tekst WHERE {
  <http://psi.udir.no/kl06/NOR01-08> ?egenskap ?tekst .
  FILTER(STRSTARTS(STR(?egenskap), "http://psi.udir.no/ontologi/kl06/vurderingsordning-"))
  FILTER(lang(?tekst) = "default")
}
```

Se også [DataProperties L–Z](DataProperties_L‐Z#vurderingsordninger-kapittel) og [[Typer og egenskaper i Grep; REST vs SPARQL|Typer-og-egenskaper-i-Grep;-REST-vs-SPARQL#laereplan_lk20]].
