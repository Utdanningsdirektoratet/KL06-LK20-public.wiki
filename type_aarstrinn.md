> - Denne siden er en del av 
>    - [[Mer i dybden]]
>    - [[Liste over alle typene i Grep]]
> - Se også ordliste-oppslag på [[årstrinn]]
> - English version: [[aarstrinn|eng_type_aarstrinn]]

<!-- <br>&#128679; &#128679; &#128679; Denne siden er ikke ferdig...  &#128679; &#128679; &#128679;
-->

<a name="aarstrinn"></a>
# 1. aarstrinn
###### Beskrivelse 
utdanningsnivå som angir progresjon i det 13-årige utdanningsløpet <a href="https://data.udir.no/kl06/v201906/aarstrinn/">Se liste over forekomster av årstrinn</a>.

**Merknad:** Et årstrinn er et nivå i utdanningen, ikke nødvendigvis hvilket år eleven er i løpet. Eksempel: vg3 kan tas over flere år.

###### Eksempel
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/semester/aarstrinn1
```
Svaret (forkortet, «…» markerer utelatt innhold):
```json
{
  "kode": "aarstrinn1",
  "uri": "http://psi.udir.no/kl06/aarstrinn1",
  "url-data": "https://data.udir.no/kl06/v201906/semester/aarstrinn1",
  "tittel": [
    {
      "spraak": "default",
      "verdi": "Første årstrinn"
    },
    "…"
  ],
  "grep-type": "http://psi.udir.no/ontologi/kl06/aarstrinn",
  "status": "https://data.udir.no/kl06/v201906/status/status_publisert",
  "numerisk-verdi": 1,
  "kortform": [
    {
      "spraak": "default",
      "verdi": "1. trinn"
    },
    "…"
  ],
  …
}
```

###### I SPARQL
Grep-typen er `u:aarstrinn` (`http://psi.udir.no/ontologi/kl06/aarstrinn`). De ti første forekomstene:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?kode ?tittel WHERE {
  ?x a u:aarstrinn ;
     u:kode ?kode .
  OPTIONAL { ?x u:tittel ?tittel FILTER(lang(?tittel) = "default") }
} ORDER BY ?kode LIMIT 10
```
Se [Greps SPARQL-tjeneste](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste) for hvordan du kjører spørringen.

###### Attributter, aarstrinn

<table>
<tr><th>Attributt</th>
    <th>Type</th>
    <th>Beskrivelse</th>
    <th>Multiplisitet</th>
</tr>
<tr>
    <td>id</td>
    <td>URI</td>
    <td>Globalt unik identifikator for årstrinnet</td>
    <td>1</td>
</tr>
<tr>
    <td>kode</td>
    <td>String</td>
    <td>Lokalt unik identifikator for årstrinnet</td>
    <td>1</td>
</tr>
<tr>
    <td>uri</td>
    <td>URI</td>
    <td>Globalt unik URL-basert identifikator for årstrinnet</td>
    <td>1</td>
</tr>
<tr>
    <td>url-data</td>
    <td>URI</td>
    <td>Unik URL-basert lenke til detaljert informasjon om årstrinnet</td>
    <td>1</td>
</tr>
<tr>
    <td>kortform</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>Kortform av årstrinnets tittel</td>
    <td>1..*</td>
</tr>
<tr>
    <td>tittel</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>Årstrinnets tittel</td>
    <td>1..*</td>
</tr>
<tr>
    <td>grep-type</td>
    <td>URI</td>
    <td>Angir typen til "aarstrinn"</td>
    <td>1</td>
</tr>
<tr>
    <td>status</td>
    <td>URI</td>
    <td>Angir om årstrinnet er "publisert" (er gjeldende/gyldig) eller "utgått"</td>
    <td>1</td>
</tr>
<tr>
    <td>numerisk-verdi</td>
    <td>Int</td>
    <td>Tall som angir årstrinnets plass i en rekkefølge etter nivå (se [[Numerisk verdi for aarstrinn tatt i bruk|Numerisk-verdi-for-aarstrinn-tatt-i-bruk]])</td>
    <td>1</td>
</tr>
<tr>
    <td>rekkefoelge</td>
    <td>Int</td>
    <td>Angir plass i rekkefølgen når elementet listes sammen med andre av samme type</td>
    <td>1</td>
</tr>
<tr>
    <td>gyldig-fra</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td>
    <td>Egenskap for aarstrinn for å angi fra hvilken dato den er gyldig</td>
    <td>0..1</td>
</tr>
<tr>
    <td>gyldig-til</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td>
    <td>Egenskap for aarstrinn for å angi siste dato den er gyldig</td>
    <td>0..1</td>
</tr>
<tr>
    <td>sist-endret</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td>
    <td>Angir når det sist ble gjort endringer i datagrunnlaget til aarstrinn</td>
    <td>1</td>
</tr>
</table>