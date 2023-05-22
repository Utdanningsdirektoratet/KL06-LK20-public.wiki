# Vurderingsordninger-kapittel i laereplan_lk20
---
> Kortversjon:<br>- Ikke bruk "vurderingsordning", bruk heller "vurderingsordninger-kapittel" i denne versjonen av Grep (v201906)<br>- "vurderingsordning" forsvinner ved neste versjon av Grep<br>- Ved neste versjon av Grep kan det hende vi restrukturerer hele dette kapittelet

> Se også tilsvarende artikkel i [SPARQL-wikien](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/vurderingsordninger-kapittel)

Dette dokumentet beskriver hvordan kapittelet "Vurderingsordning" i lærpelanen er løst i Grep, og for å gå rett på sak – det er to egenskaper for grep-typen laereplan_lk20 som handler om dette:
- vurderingsordninger-kapittel og 
- vurderingsordning

Da de første læreplanene ble skrevet, ble hele dette kapittelet samlet i ett tekstobjekt, knyttet til egenskapen "vurderingsordning". Senere ble læreplanforvalterne instruert til å fordele denne teksten over i den nye egenskapen "vurderingsordninger-kapittel". Dette for å tilfredsstille WCAG-krav, men også for å kunne skille ut ting som "standpunktvurdering", "Eksamen for elever" og "Eksamen for privatister" fra hverandre.

Dette er en slags første utgave av vurderingskapittelet i påvente av nye vurderinsgordninger knyttet til ny opplæringslov. Vi kunne legge til den nye egenskapen "vurderingsordninger-kapittel" uten å bryte kontrakt (Grep-versjon), men vi kunne ikke slette "vurderingsordning".  Derfor er begge disse egenskapene fortsatt tilstede i datagrunnlaget. I de aller fleste tilfeller finner du data i begge disse, men du skal altså kun bruke "vurderingsordninger-kapittel". Ved neste versjon av Grep (neste etter v201906) kan det hende vi restrukturerer hele dette kapittelet.

Objektet "vurderingsordninger-kapittel" kom i 2019, og etter 2021 er det 17 læreplaner (LK20) som ikke har data under "vurderingsordning" (alle disse er fastsatt etter 19.03.2021):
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

Her er en sparql-spørring som viser de 17 læreplanene som ikke har data under "vurderingsordning":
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

