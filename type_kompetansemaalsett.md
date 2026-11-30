> - Denne siden er en del av 
>    - [[Mer i dybden]]
>    - [[Liste over alle typene i Grep]]
> - Se også ordliste-oppslag på [[kompetansemålsett]]
> - English version: [[kompetansemaalsett|eng_type_kompetansemaalsett]]

<!-- <br>&#128679; &#128679; &#128679; Denne siden er ikke ferdig...  &#128679; &#128679; &#128679;
-->

<a name="kompetansemaalsett"></a>
# 1. kompetansemaalsett
###### Beskrivelse 
digital representasjon i Grep av et kompetansemålsett i en læreplan etter Kunnskapsløftet (LK06)

**Merknad:** Teknisk utgave i Grep av overbegrepet [[udir:Kompetansemaalsett|udir_Kompetansemaalsett]]. Se [[Overbegrep under Udir-navnerommet]] for hva overbegrepene er. I LK06 er kompetansemålene i et sett gruppert under hovedområder.

Forekomster av denne grep-typen: Se <a href="https://data.udir.no/kl06/v201906/kompetansemaalsett">json-array</a>.

Se også [[kompetansemaalsett_lk20|type_kompetansemaalsett_lk20]]

###### Eksempel
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/kompetansemaalsett/KMS1000
```
Svaret (forkortet, «…» markerer utelatt innhold):
```json
{
  "kode": "KMS1000",
  "uri": "http://psi.udir.no/kl06/KMS1000",
  "url-data": "https://data.udir.no/kl06/v201906/kompetansemaalsett/KMS1000",
  "tittel": [
    {
      "spraak": "default",
      "verdi": "Kompetansemål etter Vg2 - studieforberedende utdanningsprogram"
    },
    "…"
  ],
  "grep-type": "http://psi.udir.no/ontologi/kl06/kompetansemaalsett",
  "etter-fag": [
    {
      "kode": "NOR3Z22",
      "url-data": "https://data.udir.no/kl06/v201906/opplaeringsfag/NOR3Z22",
      "tittel": "Norsk for elever med samisk som førstespråk vg2 studieforberedende utdanningsprogram"
    }
  ],
  "hovedomraader-i-kontekst-av-kompetansemaalsett": [
    {
      "kode": "HO1485",
      "url-data": "https://data.udir.no/kl06/v201906/hovedomraader/HO1485"
    },
    "… 3 i alt"
  ],
  "kompetansemaal": [
    {
      "kode": "K16325",
      "url-data": "https://data.udir.no/kl06/v201906/kompetansemaal/K16325",
      "tittel": "referere på norsk muntlige samiske tekster om dagligdagse situasjoner og saker som angår skolen"
    },
    "… 14 i alt"
  ],
  "tilhoerer-laereplan": {
    "kode": "NOR3-03",
    "url-data": "https://data.udir.no/kl06/v201906/laereplaner/NOR3-03",
    "tittel": "Læreplan i norsk for elever med samisk som førstespråk"
  },
  …
}
```

###### I SPARQL
Grep-typen er `u:kompetansemaalsett` (`http://psi.udir.no/ontologi/kl06/kompetansemaalsett`). De ti første forekomstene:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?kode ?tittel WHERE {
  ?x a u:kompetansemaalsett ;
     u:kode ?kode .
  OPTIONAL { ?x u:tittel ?tittel FILTER(lang(?tittel) = "default") }
} ORDER BY ?kode LIMIT 10
```
Se [Greps SPARQL-tjeneste](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste) for hvordan du kjører spørringen.

###### Attributter, kompetansemaalsett

<table>
<tr><th>Attributt</th>
    <th>Type</th>
    <th>Beskrivelse</th>
    <th>Multiplisitet</th>
</tr>
<tr>
    <td>id</td>
    <td>UUID</td>
    <td>Globalt unik identifikator for kompetansemålsettet</td>
    <td>1</td>
</tr>
<tr>
    <td>kode</td>
    <td>String</td>
    <td>Lokalt unik identifikator for kompetansemålsettet</td>
    <td>1</td>
</tr>
<tr>
    <td>uri</td>
    <td>URI</td>
    <td>Globalt unik URL-basert identifikator for kompetansemålsettet</td>
    <td>1</td>
</tr>
<tr>
    <td>url-data</td>
    <td>URI</td>
    <td>Unik URL-basert lenke til detaljert informasjon om kompetansemålsettet</td>
    <td>1</td>
</tr>
<tr>
    <td>tittel</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>kompetansemålsettets tittel</td>
    <td>1..*</td>
</tr>
<tr>
    <td>grep-type</td>
    <td>URI</td>
    <td>Angir typen til "kompetansemaalsett"</td>
    <td>1</td>
</tr>
<tr>
    <td>etter-fag</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td>
    <td>Referanse(r) til objekter (av typen [[opplaeringsfag|type_opplaeringsfag]]) som angir hva en gruppe elever/lærlinger/privatister som er knyttet til dette kompetansemålsettet skal undervises i (fungerer som bro mellom fagkode og læreplan-sfæren)</td>
    <td>0..*</td>
</tr>
<tr>
    <td>programfag</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Referanseobjekt</a></td>
    <td>Referanse til objekt (av typen [[programfag|type_programfag]]) som angir hvilket programfag det tilhører</td>
    <td>0..1</td>
</tr>
<tr>
    <td>hovedomraader-i-kontekst-av-kompetansemaalsett</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td>
    <td>Referanse(r) til objekt(er) (av typen [[hovedomraade|type_hovedomraade]]) som angir hvilke(t) hovedområde(r) det inneholder</td>
    <td>0..*</td>
</tr>
<tr>
    <td>kompetansemaal</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td>
    <td>Referanse(r) til objekter (av typen [[kompetansemaal|type_kompetansemaal]]) som angir hvilke kompetansemål som hører til kompetansemålsettet. Hver referanse har i tillegg <code>rekkefoelge</code> (kompetansemålets plass i settet) og <code>tilhoerer-hovedomraade</code> (referanse til hovedområdet kompetansemålet står under)</td>
    <td>1..*</td>
</tr>
<tr>
    <td>tilhoerer-laereplan</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Referanseobjekt</a></td>
    <td>Referanse til objekt (av typen [[laereplan|type_laereplan]]) som angir hvilken læreplan det tilhører</td>
    <td>1</td>
</tr>
<tr><td>maal-for-kompetansemaalene-overskrift</td><td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-23-språkversjonert-tekst">språkversjonert tekst</a></td><td>Teksten (språkversjonert) som kommer som ingress under kompetansemål-overskriften i læreplanen, og som innleder listen av kompetansemålene som hører til kompetansemålsettet.<br>
Eksempel: "Mål for opplæringen er at eleven skal kunne"</td><td>1..*</td></tr>
<tr>
    <td>benyttes-paa-aarstrinn</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td>
    <td>Liste over årstrinn som dette kompetansemålsettet gjelder for</td>
    <td>0..*</td>
</tr>
<tr>
    <td>etter-aarstrinn</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td>
    <td>Egenskap for kompetansemålsett for å angi etter hvilket årstrinn kompetansen som er beskrevet i kompetansemålsettet skal være oppnådd</td>
    <td>0..*</td>
</tr>
</table>
