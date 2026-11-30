> - Denne siden er en del av 
>    - [[Mer i dybden]]
>    - [[Liste over alle typene i Grep]]
> - Se også ordliste-oppslag på [[kompetansemålsett]]
> - English version: [[kompetansemaalsett_lk20|eng_type_kompetansemaalsett_lk20]]

<a name="kompetansemaalsett_lk20"></a>
# 1. kompetansemaalsett_lk20
###### Beskrivelse 
digital representasjon i Grep av et kompetansemålsett i en læreplan etter Kunnskapsløftet (LK20)

**Merknad:** Teknisk utgave i Grep av overbegrepet [[udir:Kompetansemaalsett|udir_Kompetansemaalsett]]. Se [[Overbegrep under Udir-navnerommet]] for hva overbegrepene er.

Forekomster av denne grep-typen: Se <a href="https://data.udir.no/kl06/v201906/kompetansemaalsett-lk20">json-array</a>.

Se også [[kompetansemaalsett|type_kompetansemaalsett]] (LK06).

###### Eksempel
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/kompetansemaalsett-lk20/KV1109
```
Svaret (forkortet, «…» markerer utelatt innhold):
```json
{
  "kode": "KV1109",
  "uri": "http://psi.udir.no/kl06/KV1109",
  "url-data": "https://data.udir.no/kl06/v201906/kompetansemaalsett-lk20/KV1109",
  "tittel": {
    "tekst": [
      {
        "spraak": "default",
        "verdi": "Kompetansemål og vurdering 7. trinn"
      },
      "…"
    ],
    "forskrift": true
  },
  "grep-type": "http://psi.udir.no/ontologi/kl06/kompetansemaalsett_lk20",
  "status": "https://data.udir.no/kl06/v201906/status/status_publisert",
  "kompetansemaal": [
    {
      "kode": "KM14176",
      "url-data": "https://data.udir.no/kl06/v201906/kompetansemaal-lk20/KM14176",
      "tittel": "lese lyrikk, noveller, fagtekster og annen skjønnlitteratur og sakprosa på bokmål og nynorsk, svensk og dansk og samtale om formål, form og innhold"
    },
    "… 17 i alt"
  ],
  "etter-aarstrinn": [
    {
      "kode": "aarstrinn7",
      "url-data": "https://data.udir.no/kl06/v201906/aarstrinn/aarstrinn7",
      "tittel": "Syvende årstrinn"
    }
  ],
  "etter-fag": [
    {
      "kode": "NOR1Z51",
      "url-data": "https://data.udir.no/kl06/v201906/opplaeringsfag/NOR1Z51",
      "tittel": "Norsk 5. årstrinn"
    },
    "… 3 i alt"
  ],
  "tilhoerer-laereplan": {
    "kode": "NOR01-08",
    "url-data": "https://data.udir.no/kl06/v201906/laereplaner-lk20/NOR01-08",
    "tittel": "Læreplan i norsk"
  }
}
```

###### I SPARQL
Grep-typen er `u:kompetansemaalsett_lk20` (`http://psi.udir.no/ontologi/kl06/kompetansemaalsett_lk20`). Kompetansemålsettene i læreplanen NOR01-08, med årstrinn:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?kode ?tittel ?aarstrinn WHERE {
  ?ks a u:kompetansemaalsett_lk20 ;
      u:tilhoerer-laereplan <http://psi.udir.no/kl06/NOR01-08> ;
      u:kode ?kode ;
      u:tittel ?tittel ;
      u:etter-aarstrinn/u:kode ?aarstrinn .
  FILTER(lang(?tittel) = "default")
} ORDER BY ?kode
```
Se [Greps SPARQL-tjeneste](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste) for hvordan du kjører spørringen.

###### Attributter, kompetansemaalsett_lk20
<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>

<tr><td>id</td><td>UUID</td><td>Globalt unik identifikator for kompetansemålsett</td><td>1</td></tr>

<tr><td>kode</td><td>String</td><td>Lokalt unik identifikator for kompetansemålsett</td><td>1</td></tr>

<tr><td>uri</td><td>URI</td><td>Unik URL-basert identifikator for kompetansemålsett</td><td>1</td></tr>

<tr><td>url-data</td><td>URI</td><td>Unik URL-basert lenke til detaljert informasjon om kompetansemålsett</td><td>1</td></tr>

<tr><td>tittel</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">Forskriftstekst</a></td><td>Tittel på kompetansemålsett</td><td>1</td></tr>

<tr><td>kortform</td><td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td><td>Kortform av tittel</td><td>1..*</td></tr>

<tr><td>grep-type</td><td>URI</td><td>Angir typen til "kompetansemaalsett_lk20"</td><td>1</td></tr>

<tr><td>rekkefoelge</td><td>Int</td><td>Angir plass i rekkefølgen når kompetansemålsettet listes opp i læreplanen</td><td>1</td></tr>

<tr><td>forklaring</td><td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td><td>Pedagogisk tekst som ikke er en del av forskriften, men skrevet av læreplanforfatterne eller de som forvalter læreplanen (for tiden ikke i bruk, så arrayet er tomt)</td><td>0..*</td></tr>

<tr><td>status</td><td>URI</td><td>Angir om kompetansemålsettet er "publisert" (er gjeldende/gyldig) eller "utgått"</td><td>1</td></tr>

<tr><td>sist-endret</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td><td>Angir når det sist ble gjort endringer i datagrunnlaget til kompetansemålsettet</td><td>1</td></tr>

<tr><td>kompetansemaal-overskrift</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">Forskriftstekst</a></td><td>Kapitteloverskrift</td><td>1</td></tr>

<tr><td>kompetansemaal-ingress</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">Forskriftstekst</a></td><td>Teksten (språkversjonert) som kommer som ingress under kompetansemål-overskriften, og som innleder listen av kompetansemålene som hører til kompetansemålsettet.<br>
Eksempel: "Mål for opplæringen er at eleven skal kunne"</td><td>1</td></tr>

<tr><td>kompetansemaal</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td><td>
Referanse(r) til objekter (av typen [[kompetansemaal_lk20|type_kompetansemaal_lk20]]) som angir hvilke kompetansemål som hører til kompetansemålsettet</td><td>1..*</td></tr>
<tr>
    <td><a href="#underveisvurdering">underveisvurdering</a></td>
    <td>Objekt</a></td>
    <td>Forskriftstekst for kompetansemålsettet som beskriver underveisvurdering</td>
    <td>1</td>
</tr>
<tr>
    <td><a href="#standpunktvurdering">standpunktvurdering</a></td>
    <td>Objekt</td>
    <td>Forskriftstekst for kompetansemålsettet som beskriver standpunktvurdering. Objektet finnes på alle kompetansemålsett, men <code>overskrift</code> og <code>beskrivelse</code> er <code>null</code> for de som ikke har et eget avsnitt om standpunktvurdering</td>
    <td>1</td>
</tr>
<tr>
    <td>etter-fag</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td>
    <td>Referanse(r) til objekter (av typen [[opplaeringsfag|type_opplaeringsfag]]) som angir hva en gruppe elever/lærlinger/privatister som er knyttet til dette kompetansemålsettet skal undervises i (fungerer som bro mellom fagkode og læreplan-sfæren)</td>
    <td>1..*</td>
</tr>
<tr>
    <td>etter-aarstrinn</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td>
    <td>Egenskap for kompetansemålsett for å angi etter hvilket årstrinn kompetansen skal være oppnådd</td>
    <td>0..*</td>
</tr>
<tr>
    <td>benyttes-paa-aarstrinn</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td>
    <td>Liste over årstrinn som dette kompetansemålsettet gjelder for</td>
    <td>0..*</td>
</tr>
<tr>
    <td>tilhoerer-laereplan</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Referanseobjekt</a></td>
    <td>Angir hvilken læreplan dette kompetansemålsettet er en del av</td>
    <td>1</td>
</tr>
</table>


<a name="underveisvurdering"></a>
## 1.1 underveisvurdering
###### Beskrivelse 
Forskriftstekst for kompetansemålsettet som beskriver underveisvurdering.

###### Attributter, underveisvurdering

<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>

<tr>
    <td>overskrift</td>
    <td>Objekt med array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">språkversjonert forskriftstekst</td>
    <td>Fast overskrift til kompetansemålsettets avsnitt om underveisvurdering.<br>
    Eksempel, nynorsk: "Undervegsvurdering"</td>
    <td>1</td>
</tr>
<tr>
    <td>beskrivelse</td>
    <td>Objekt med array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">språkversjonert forskriftstekst</td>
    <td>Forskriftstekst med kompetansemålsettets avsnitt om underveisvurdering.</td>
    <td>1</td>
</tr>
<tr>
    <td>forklaring</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>Pedagogisk tekst som ikke er en del av forskriften, men skrevet av læreplanforfatterne eller de som forvalter læreplanen, knyttet til objektet</td>
    <td>0..*</td>
</tr>

</table>

<a name="standpunktvurdering"></a>
## 1.2 standpunktvurdering
###### Beskrivelse 
Forskriftstekst for kompetansemålsettet som beskriver standpunktvurdering.

###### Attributter, standpunktvurdering

<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>

<tr>
    <td>overskrift</td>
    <td>Objekt med array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">språkversjonert forskriftstekst</a></td>
    <td>Fast overskrift til kompetansemålsettets avsnitt om standpunktvurdering.<br>
    Eksempel: "Standpunktvurdering"</td>
    <td>0..1</td>
</tr>
<tr>
    <td>beskrivelse</td>
    <td>Objekt med array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">språkversjonert forskriftstekst</a></td>
    <td>Forskriftstekst med kompetansemålsettets avsnitt om standpunktvurdering.</td>
    <td>0..1</td>
</tr>
<tr>
    <td>forklaring</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>Pedagogisk tekst som ikke er en del av forskriften, men skrevet av læreplanforfatterne eller de som forvalter læreplanen, knyttet til objektet</td>
    <td>0..*</td>
</tr>

</table>
