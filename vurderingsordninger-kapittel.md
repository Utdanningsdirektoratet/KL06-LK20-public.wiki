# Vurderingsordninger-kapittel i laereplan_lk20

## Definisjon | Definition
- @nob: "vurderingsordninger-kapittel": _egenskap for læreplan (LK20) som inneholder kapittelet «Vurderingsordning», fordelt på egne deler (blant annet standpunktvurdering, eksamen for elever og eksamen for privatister)_
- @eng: "examination-and-assessment-chapter": _property of curriculum (LK20) that holds the chapter "Vurderingsordning" (examination and assessment), divided into separate parts (including overall achievement grade, examination for pupils and examination for external candidates)_
---
> Oppsummering:<br>- Ikke bruk "vurderingsordning-kapittel", bruk heller "vurderingsordninger-kapittel" i denne versjonen av Grep (v201906)<br>- "vurderingsordning-kapittel" forsvinner ved neste versjon av Grep<br>- Ved neste versjon av Grep kan det hende vi restrukturerer hele dette kapittelet

> Se også tilsvarende artikkel i [SPARQL-wikien](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/vurderingsordninger-kapittel)

Dette dokumentet beskriver hvordan kapittelet under overskriften "Vurderingsordning" i læreplanen er løst i Grep, og for å gå rett på sak – det er to egenskaper for grep-typen laereplan_lk20 som handler om dette:
- "vurderingsordninger-kapittel" og 
- "vurderingsordning-kapittel" (samme som "vurderingsordning" i SPARQL)

![image](https://raw.githubusercontent.com/wiki/Utdanningsdirektoratet/KL06-LK20-public/bilder/vurderingsordninger-kapittel_1.png)<br>
_Utsnitt av kapittelet i læreplanen_

Da de første læreplanene ble skrevet, ble hele dette kapittelet samlet i ett tekstobjekt, knyttet til egenskapen "vurderingsordning-kapittel". Senere ble læreplanforvalterne instruert til å fordele denne teksten over i den nye egenskapen "vurderingsordninger-kapittel". Dette i hovedsak for å tilfredsstille WCAG-krav for overskrifter som "standpunktvurdering", "Eksamen for elever" og "Eksamen for privatister".

Vi kunne legge til den nye egenskapen "vurderingsordninger-kapittel" uten å bryte kontrakt (Grep-versjon), men vi kunne ikke slette "vurderingsordning-kapittel".  Derfor er begge disse egenskapene fortsatt tilstede i datagrunnlaget. I de aller fleste tilfeller finner du data i begge disse, men du skal altså kun bruke "vurderingsordninger-kapittel". Ved neste versjon av Grep (neste etter v201906) kan det hende vi restrukturerer hele dette kapittelet.

Objektet "vurderingsordninger-kapittel" kom i 2019, og etter mars 2021 er det i skrivende stund 17 læreplaner (LK20) som ikke har data under "vurderingsordning-kapittel" (alle disse er fastsatt etter 19.03.2021):
- ANG03-02
- BAN03-02
- BET03-02
- IMF03-02
- ISL03-01
- MFF03-01
- MOT03-01
- TAK03-02
- TMF03-02
- VBL03-02
- VOA03-02
- SNE03-01
- TLT03-01
- DRF02-01
- DRO02-01
- FSP01-03
- PSP01-03

Her er en sparql-spørring som viser de 17 læreplanene som ikke har data under "vurderingsordning-kapittel":
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
select * where { 
	?s a u:laereplan_lk20 ;
           u:fastsatt-dato ?fastsatt .
    FILTER NOT EXISTS {
        ?s a u:laereplan_lk20 ;
           u:vurderingsordning [] .
           }    
} ORDER BY ?fastsatt
```

