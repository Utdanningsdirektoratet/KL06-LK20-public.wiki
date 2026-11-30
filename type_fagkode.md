> - Denne siden er en del av 
>    - [[Mer i dybden]]
>    - [[Liste over alle typene i Grep]]
> - Se også ordliste-oppslag på [[fagkode]]
> - English version: [[fagkode|eng_type_fagkode]]

<a name="fagkode"></a>
# 1. fagkode
###### Beskrivelse 
identifikator for et fag eller en del av et fag, brukt til å angi opplæring, eksamensgjennomføring, vurdering og dokumentasjon <a href="https://data.udir.no/kl06/v201906/fagkoder">Se liste over forekomster av fagkoder</a>.

**Merknad:** Eksempel: MAT0011 «Matematikk 10. årstrinn, muntlig».

###### Eksempel
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/fagkoder/NOR1260
```
Svaret (forkortet, «…» markerer utelatt innhold):
```json
{
  "kode": "NOR1260",
  "uri": "http://psi.udir.no/kl06/NOR1260",
  "url-data": "https://data.udir.no/kl06/v201906/fagkoder/NOR1260",
  "tittel": [
    {
      "spraak": "default",
      "verdi": "Norsk, vg1 studieforberedende utdanningsprogram, skriftlig"
    },
    "…"
  ],
  "grep-type": "http://psi.udir.no/ontologi/kl06/fagkode",
  "status": "https://data.udir.no/kl06/v201906/status/status_publisert",
  "fagtype": {
    "kode": "fagtype_fellesfag",
    "url-data": "https://data.udir.no/kl06/v201906/fagtyper/fagtype_fellesfag",
    "tittel": "Fellesfag"
  },
  "opplaeringsnivaa": {
    "kode": "opplaeringsnivaa_videregaaende",
    "url-data": "https://data.udir.no/kl06/v201906/opplaeringsnivaa/opplaeringsnivaa_videregaaende",
    "tittel": "Videregående opplæring"
  },
  "opplaeringsfag": [
    {
      "kode": "NOR1Z63",
      "url-data": "https://data.udir.no/kl06/v201906/opplaeringsfag/NOR1Z63",
      "tittel": "Norsk vg1 studieforberedende utdanningsprogram"
    }
  ],
  "vurderingsordning": [
    {
      "trekkordning": {
        "kode": "trekkordning_1",
        "url-data": "https://data.udir.no/kl06/v201906/trekkordninger/trekkordning_1",
        "tittel": "Ingen eksamen"
      },
      "type-eksamensordning": {
        "kode": "eksamensordning_1",
        "url-data": "https://data.udir.no/kl06/v201906/eksamensordninger/eksamensordning_1",
        "tittel": "Ingen eksamen"
      },
      "vurderingsuttrykk": {
        "kode": "vurderingsuttrykk_tall",
        "url-data": "https://data.udir.no/kl06/v201906/vurderingsuttrykk/vurderingsuttrykk_tall",
        "tittel": "Tall"
      },
      "elevtype": "http://psi.udir.no/ontologi/eksamen_vurdering_elev",
      "standpunktvurdering": false
    },
    "…"
  ]
}
```

###### I SPARQL
Grep-typen er `u:fagkode` (`http://psi.udir.no/ontologi/kl06/fagkode`). Gjeldende fagkoder av fagtypen fellesfag:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?kode ?tittel WHERE {
  ?fk a u:fagkode ;
      u:kode ?kode ;
      u:tittel ?tittel ;
      u:fagtype <http://psi.udir.no/kl06/fagtype_fellesfag> ;
      u:status <https://data.udir.no/kl06/v201906/status/status_publisert> .
  FILTER(lang(?tittel) = "default")
} ORDER BY ?kode
```
Se [Greps SPARQL-tjeneste](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste) for hvordan du kjører spørringen.

###### Attributter, fagkode

<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>

<tr><td>id</td><td>UUID</td><td>Globalt unik identifikator for fagkoden</td><td>1</td></tr>

<tr><td>kode</td><td>String</td><td>Lokalt unik identifikator for fagkoden</td><td>1</td></tr>

<tr><td>uri</td><td>URI</td><td>Unik URL-basert identifikator for fagkoden</td><td>1</td></tr>

<tr><td>url-data</td><td>URI</td><td>Unik URL-basert lenke til detaljert informasjon om fagkoden</td><td>1</td></tr>

<tr><td>tittel</td><td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td><td>Fagkodens tittel</td><td>1..*</td></tr>

<tr><td>grep-type</td><td>URI</td><td>Angir typen til "fagkode"</td><td>1</td></tr>

<tr><td>status</td><td>URI</td><td>Angir om fagkoden er "publisert" (er gjeldende/gyldig) eller "utgått"</td><td>1</td></tr>

<tr><td>sist-endret</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td><td>Angir når det sist ble gjort endringer i datagrunnlaget til fagkode</td><td>1</td></tr>

<tr><td>merkelapper</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td><td>
Referanse(r) til objekter (av typen [[merkelapp|type_merkelapp]]) som tilknytter fagkoden en semantisk knagg/tag til markerings- og filtreringsformål. Se liste over mulige <a href="https://data.udir.no/kl06/v201906/merkelapper">merkelapper</a>.</td><td>0..*</td></tr>

<tr><td><a href="#vurderingsordning">vurderingsordning</a></td><td>Array</td><td>Array av objekter (for hhv. elev og privatist) som samler informasjon om vurderingsordning.</td><td>0..*</td></tr>

<tr><td>opplaeringsfag</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td><td>Referanse til objekter (av grep-typen [[opplaeringsfag|type_opplaeringsfag]]) som angir hva en gruppe elever/lærlinger/privatister skal undervises i (fungerer som bro mellom fagkode og læreplan)</td><td>0..*</td></tr>

<tr><td>benyttes-sammen-med</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td><td>Egenskap for fagkode for å angi andre fagkoder denne hører sammen med (i samme opplæringsfag)</td><td>0..*</td></tr>

<tr><td>erstatter</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td><td>Angir hvilke(n) fagkode(r) dette erstatter</td><td>0..*</td></tr>

<tr><td>erstattes-av</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td><td>Angir hvilke(n) fagkode(r) dette erstattes av</td><td>0..*</td></tr>

<tr><td>omfang-totalt</td><td>Int</td><td>Egenskap for fagkode for å angi hvor mange timer (60 min.-enheter) den er tildelt for et undervisningsår</td><td>0..1</td></tr>

<tr><td>omfang-vitnemaal</td><td>Int</td><td>Egenskap for fagkode for å angi hvor mange timer (60 min.-enheter) som blir påført vitnemålet</td><td>0..1</td></tr>

<tr><td>&#128721  <i>omfang-til-naa</i></td><td><i>Int</i></td><td><i>Egenskap som ikke lenger er i bruk, men finnes for noen tidligere fagkoder. Denne ble brukt til å angi hvor mange timer (60 min.-enheter) eleven hittil har oppnådd ved avbrutt flerårig fag. I dag gjelder fagkoder for ett årstrinn av gangen, og vi bruker heller "omfang-totalt" og "omfang-vitnemaal" til å uttrykke det samme.</i></td><td><i>0..1</i></td></tr>

<tr><td><a href="#naar-kan-man-ta-eksamen">naar-kan-man-ta-eksamen</a></td><td>Objekt</td><td>Egenskap for fagkode for å angi første og eventuelt siste mulige semester det kan tas eksamen</td><td>0..1</td></tr>

<tr><td><a href="#naar-gis-det-undervisning">naar-gis-det-undervisning</a></td><td>Objekt</td><td>Egenskap for fagkode for å angi første og eventuelt siste mulige semester det kan gis undervisning</td><td>0..1</td></tr>

<tr><td><a href="#sensur">sensur</a></td><td>Objekt</td><td>Egenskap for fagkode for å angi om sensuren er administrert sentralt eller lokalt</td><td>0..1</td></tr>

<tr><td><a href="#oppgave">oppgave</a></td><td>Objekt</td><td>Egenskap for fagkode for å angi om eksamen er sentralt gitt, eller lokalt gitt</td><td>0..1</td></tr>

<tr><td>tilleggsopplysninger</td><td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td><td>Egenskap for å angi administrativ tilleggsinformasjon</td><td>0..1</td></tr>

<tr><td>bygger-paa-fag</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td><td>Egenskap for å angi hvilke(n) fagkode(r) denne bygger på</td><td>0..*</td></tr>

<tr><td>gyldig-fra</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td><td>Egenskap for fagkode for å angi fra hvilken dato den er gyldig</td><td>0..1</td></tr>

<tr><td>gyldig-til</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td><td>Egenskap for fagkode for å angi siste dato den er gyldig</td><td>0..1</td></tr>

<tr><td>iso-639-2-kode</td><td>URI</td><td>Egenskap for fagkoder for "språkfag" for å angi hvilket språk faget handler om etter formen http://psi.oasis-open.org/iso/639#[kode]</td><td>0..1</td></tr>

<tr><td>fagtype</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td><td>Referanse til objekter (av grep-typen [[fagtype|type_fagtype]]) som angir hvilke(n) type(r) fag denne fagkoden hører til.<br>Definisjon fagtype:<br>"Gruppering av fag etter <a href="https://sokeresultat.udir.no/?query=udir-1"><i>Rundskriv Udir-1-[et gitt årstall]</a></i>".<br>
(se også <a href="https://data.udir.no/kl06/v201906/fagtyper">liste over fagtyper</a>)
</td><td>0..*</td></tr>

<tr><td>opplaeringsnivaa</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td><td>Referanse(r) til objekter (av grep-typen [[opplaeringsnivaa|type_opplaeringsnivaa]]) som angir hvilke(t) opplæringsnivå fagkoden gjelder for.<br>
(<a href="https://data.udir.no/kl06/v201906/opplaeringsnivaa">liste over opplæringsnivå</a>)
</td><td>0..*</td></tr>

<tr><td>spraaknivaa</td><td>Objekt</td><td>Egenskap for fagkoder som er språkfag, og som angir nivå etter CEFR-rammeverket. Objekt av grep-typen [[spraaknivaa|type_spraaknivaa]]. Verdien er <code>null</code> for fagkoder som ikke er språkfag</td><td>0..1</td></tr>

<tr><td>tilleggseksamen-ikke-normalt-loep</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td><td>Egenskap for fagkode for å angi tilleggseksamen(er) for alle som ikke har fulgt normalt opplæringsløp (se [[GREPF-1939]]). Hver referanse er til en annen fagkode. Tomt array hvis fagkoden ikke er koblet mot noen tilleggseksamen</td><td>0..*</td></tr>

<tr><td>kortform</td><td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td><td>Kortform av tittel</td><td>0..*</td></tr>

</table>

<a name="vurderingsordning"></a>
## 1.1. vurderingsordning

###### Beskrivelse 
Beskriver vurdering for elev og/eller privatist.<br>
Arrayet kan maksimalt bestå av to forekomster av vurderingsordninger, én for hver av "elevtypene" elevtype_elev og elevtype_privatist. 
###### Verdt å merke seg om elevtyper
Vi har bare to målgrupper/kandidat-typer i dag; elev og privatist. For fagkoder som har opplæring i bedrift, må elev tolkes som "lærling" og privatist som "praksiskandidat eller andre som ikke følger normalt løp". I tillegg må elev i fagkoder for voksenopplæring (fagkoder med merkelappen "for_voksenopplaering") tolkes som "deltaker".

###### Attributter, vurderingsordning
<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>
<tr><td>elevtype</td><td>URI</td><td>Angir målgruppen for vurderingsordningen, enten "http://psi.udir.no/ontologi/eksamen_vurdering_elev" eller "http://psi.udir.no/ontologi/eksamen_vurdering_privatist"</td><td>1</td></tr>
<tr><td>trekkordning</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Referanseobjekt</a></td><td>Referanse til objekt (grep-typen trekkordning (se <a href="https://data.udir.no/kl06/v201906/trekkordninger">liste</a>)) som angir hvilken trekkordning som gjelder for fagkoden for den gitte målgruppen (elev/privatist), etter opplæringsforskrifta § 9-28 (<a href="https://www.udir.no/regelverkstolkninger/opplaring/forskrift-om-grunnskoleopplaringa-og-den-vidaregaande-opplaringa-opplaringsforskrifta/tredje-delen--fellesreglar-for-grunnskoleopplaringa-og-den-vidaregaande-opplaringa-for-barn-og-unge/kapittel-9-individuell-vurdering/v.-eksamen/-9-28-eksamensformer-tidsramme-og-trekk-av-elevar-til-eksamen">Eksamensformer, tidsramme og trekk av elevar til eksamen, med Udirs tolking</a>).</td><td>0..1</td></tr>

<tr><td>type-eksamensordning</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Referanseobjekt</a></td><td>Referanse til objekt (grep-typen eksamensordning (se <a href="https://data.udir.no/kl06/v201906/eksamensordninger">liste</a>)) som angir hvilken type eksamensordning som gjelder for målgruppen angitt i vurderingsordningen</td><td>0..1</td></tr>

<tr><td>vurderingsuttrykk</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Referanseobjekt</a></td><td>Referanse til objekt (grep-typen vurderingsuttrykk (se <a href="https://data.udir.no/kl06/v201906/vurderingsuttrykk">liste</a>)) som skal føres for målgruppen angitt i vurderingsordningen</td><td>0..1</td></tr>

<tr><td>eksamensform-paa-vitnemaalet</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Referanseobjekt</a></td><td>Referanse til objekt (av grep-typen eksamensform (se <a href="https://data.udir.no/kl06/v201906/eksamensformer">liste</a>)) som angir hvilken eksamensform som skal føres på vitnemålet for målgruppen angitt i vurderingsordningen</td><td>0..1</td></tr>

<tr><td>standpunktvurdering</td><td>Boolean</td><td>Boolsk verdi om vurderingsordningen skal inneholde standpunktsvurdering</td><td>1</td></tr>

<tr><td>halvaarsvurdering-2-benyttes-ved-inntak-til-hoeyere-trinn-VIGO</td><td>Boolean</td><td>Egenskap for vurderingsordning uten standpunktvurdering for å angi om halvårsvurdering benyttes ved inntak til høyere trinn i videregående skole (<a href="http://vigo.no">vigo.no</a>)</td><td>1</td></tr>

<tr><td><a name="hoeyeste-nivaa"></a>hoeyeste-nivaa</td><td>Boolean</td><td>Egenskap for vurderingsordning for å angi om den representerer høyeste nivå</td><td>1</td></tr>
</table>

<a name="naar-kan-man-ta-eksamen"></a>
## 1.2. naar-kan-man-ta-eksamen

###### Beskrivelse 
Egenskap for fagkode for å angi første og eventuelt siste mulige semester det kan tas eksamen. <br>
I RDF/SPARQL er objektene nedenfor forflatet/sammenslått slik:
- <a href="http://psi.udir.no/ontologi/kl06/naar-kan-man-ta-eksamen-foerste-semester">naar-kan-man-ta-eksamen-foerste-semester</a> med verdi, f.eks. <a href="http://psi.udir.no/kl06/semester_hoest_2008">semester_hoest_2008</a>
- <a href="http://psi.udir.no/ontologi/kl06/naar-kan-man-ta-eksamen-siste-semester">naar-kan-man-ta-eksamen-siste-semester</a> med verdi, f.eks. <a href="http://psi.udir.no/kl06/semester_hoest_2008">semester_hoest_2008</a>

###### Attributter, naar-kan-man-ta-eksamen
<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>
<tr><td><a href="#naar-kan-man-ta-eksamen-foerste-semester">
foerste-semester</a></td><td>Referanse til objekt</td><td>Referanse og beskrivelse på første semester det kan tas eksamen </td><td>0..1</td></tr>

<tr><td><a href="#naar-kan-man-ta-eksamen-siste-semester">
siste-semester</a></td><td>Referanse til objekt</td><td>Referanse og beskrivelse på siste semester det kan tas eksamen </td><td>0..1</td></tr>
</table>

<a name="naar-kan-man-ta-eksamen-foerste-semester"></a>
### 1.2.1 foerste-semester
###### Beskrivelse 
Egenskap for fagkode for å angi første semester det kan tas eksamen
###### Attributter, foerste-semester
<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>
<tr><td>beskrivelse</a></td><td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td><td>Eksempel: "Vår 2008"</td><td>1</td></tr>

<tr><td>uri</a></td><td>URI</td><td>Unik URL-basert identifikator for aktuelt semester</td><td>1</td></tr>

<tr><td>grep-type</a></td><td>URI</td><td>Angir typen til aktuelt semester til grep-typen "[[semester|type_semester]]" (se <a href="https://data.udir.no/kl06/v201906/semester">liste</a>) </td><td>1</td></tr>
</table>


<a name="naar-kan-man-ta-eksamen-siste-semester"></a>
### 1.2.2 siste-semester
###### Beskrivelse 
Egenskap for fagkode for å angi siste semester det kan tas eksamen
###### Attributter, siste-semester
<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>
<tr><td>beskrivelse</a></td><td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td><td>Eksempel: "Vår 2008"</td><td>1</td></tr>

<tr><td>uri</a></td><td>URI</td><td>Unik URL-basert identifikator for aktuelt semester</td><td>1</td></tr>

<tr><td>grep-type</a></td><td>URI</td><td>Angir typen til aktuelt semester til grep-typen "[[semester|type_semester]]" (se <a href="https://data.udir.no/kl06/v201906/semester">liste</a>) </td><td>1</td></tr>
</table>


<a name="naar-gis-det-undervisning"></a>
## 1.3. naar-gis-det-undervisning

###### Beskrivelse 
Egenskap for fagkode for å angi første og eventuelt siste semester det kan gis undervisning.<br>
I RDF/SPARQL er objektene nedenfor forflatet/sammenslått slik:
- <a href="http://psi.udir.no/ontologi/kl06/naar-gis-det-undervisning-foerste-semester">naar-gis-det-undervisning-foerste-semester</a> med verdi, f.eks. <a href="http://psi.udir.no/kl06/semester_hoest_2008">semester_hoest_2008</a>
- <a href="http://psi.udir.no/ontologi/kl06/naar-gis-det-undervisning-siste-semester">naar-gis-det-undervisning-siste-semester</a> med verdi, f.eks. <a href="http://psi.udir.no/kl06/semester_hoest_2008">semester_hoest_2008</a>

###### Attributter, naar-gis-det-undervisning
<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>
<tr><td><a href="#naar-gis-det-undervisning-foerste-semester">
foerste-semester</a></td><td>Referanse til objekt</td><td>Referanse og beskrivelse på første semester det kan gis undervisning</td><td>0..1</td></tr>

<tr><td><a href="#naar-gis-det-undervisning-siste-semester">
siste-semester</a></td><td>Referanse til objekt</td><td>Referanse og beskrivelse på siste semester det kan gis undervisning</td><td>0..1</td></tr>
</table>

<a name="naar-gis-det-undervisning-foerste-semester"></a>
### 1.3.1 foerste-semester
###### Beskrivelse 
Egenskap for fagkode for å angi første semester det kan gis undervisning
###### Attributter, foerste-semester
<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>
<tr><td>beskrivelse</a></td><td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td><td>Eksempel: "Høst 2008"</td><td>1</td></tr>

<tr><td>uri</a></td><td>URI</td><td>Unik URL-basert identifikator for aktuelt semester</td><td>1</td></tr>

<tr><td>grep-type</a></td><td>URI</td><td>Angir typen til aktuelt semester til grep-typen "[[semester|type_semester]]" (se <a href="https://data.udir.no/kl06/v201906/semester">liste</a>) </td><td>1</td></tr>
</table>


<a name="naar-gis-det-undervisning-siste-semester"></a>
### 1.3.2 siste-semester
###### Beskrivelse 
Egenskap for fagkode for å angi siste semester det kan gis undervisning
###### Attributter, siste-semester
<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>
<tr><td>beskrivelse</a></td><td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td><td>Eksempel: "Høst 2008"</td><td>1</td></tr>

<tr><td>uri</a></td><td>URI</td><td>Unik URL-basert identifikator for aktuelt semester</td><td>1</td></tr>

<tr><td>grep-type</a></td><td>URI</td><td>Angir typen til aktuelt semester til grep-typen "[[semester|type_semester]]" (se <a href="https://data.udir.no/kl06/v201906/semester">liste</a>) </td><td>1</td></tr>
</table>




<a name="sensur"></a>
## 1.4 sensur
###### Beskrivelse 
Egenskap for fagkode for å angi om sensuren er administrert sentralt eller lokalt
###### Attributter, sensur
<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>
<tr><td>beskrivelse</a></td><td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td><td>Eksempel: "Lokal" eller "Sentral"</td><td>1</td></tr>

<tr><td>uri</a></td><td>URI</td><td>Unik URL-basert identifikator for aktuell sensur.<br>Enten "http://psi.udir.no/kl06/sensur_lokal" eller "http://psi.udir.no/kl06/sensur_sentral"
</td><td>1</td></tr>

<tr><td>grep-type</a></td><td>URI</td><td>Angir typen til aktuell sensur til grep-typen "[[sensur|type_sensur]]" (ingen liste)</td><td>1</td></tr>
</table>

<a name="oppgave"></a>
## 1.5 oppgave
###### Beskrivelse 
Egenskap for fagkode for å angi om eksamen er sentralt gitt, eller lokalt gitt
###### Attributter, oppgave
<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>
<tr><td>beskrivelse</a></td><td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td><td>Eksempel: "Lokal" eller "Sentral"</td><td>1</td></tr>

<tr><td>uri</a></td><td>URI</td><td>Unik URL-basert identifikator for aktuell oppgave.<br>Enten "http://psi.udir.no/kl06/oppgave_lokal" eller "http://psi.udir.no/kl06/oppgave_sentral"
</td><td>1</td></tr>

<tr><td>grep-type</a></td><td>URI</td><td>Angir typen til aktuell oppgave til grep-typen "[[oppgave|type_oppgave]]" (ingen liste)</td><td>1</td></tr>
</table>