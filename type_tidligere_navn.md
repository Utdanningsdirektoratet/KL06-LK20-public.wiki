> - Denne siden er en del av 
>    - [[Mer i dybden]]
>    - [[Liste over alle typene i Grep]]
> - Se også [[GREPF-1403]] (datert historikk)
> - English version: [[tidligere_navn|eng_type_tidligere_navn]]

<!-- <br>&#128679; &#128679; &#128679; Denne siden er ikke ferdig...  &#128679; &#128679; &#128679;
-->

<a name="tidligere_navn"></a>
# 1. tidligere_navn
###### Beskrivelse 
opplysning om tidligere tittel, navn eller ordlyd på et utdanningsprogram, et programområde eller en merknad, med perioden da den gjaldt og referanse til objektet som gjelder i dag

Forekomster av denne grep-typen: Se <a href="https://data.udir.no/kl06/v201906/tidligere-navn">json-array</a>.

###### Eksempel
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/tidligere-navn/tidligere_navn_1
```
Svaret (forkortet, «…» markerer utelatt innhold):
```json
{
  "kode": "tidligere_navn_1",
  "uri": "http://psi.udir.no/kl06/tidligere_navn_1",
  "url-data": "https://data.udir.no/kl06/v201906/tidligere-navn/tidligere_navn_1",
  "tittel": [
    {
      "spraak": "default",
      "verdi": "Helse- og sosialfag"
    },
    "…"
  ],
  "grep-type": "http://psi.udir.no/ontologi/kl06/tidligere_navn",
  "status": "https://data.udir.no/kl06/v201906/status/status_publisert",
  "tidligere-navn-for": {
    "kode": "HS",
    "url-data": "https://data.udir.no/kl06/v201906/utdanningsprogram/HS",
    "tittel": "Helse- og oppvekstfag"
  },
  …
}
```

###### I SPARQL
Grep-typen er `u:tidligere_navn` (`http://psi.udir.no/ontologi/kl06/tidligere_navn`). De ti første forekomstene:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?kode ?tittel WHERE {
  ?x a u:tidligere_navn ;
     u:kode ?kode .
  OPTIONAL { ?x u:tittel ?tittel FILTER(lang(?tittel) = "default") }
} ORDER BY ?kode LIMIT 10
```
Se [Greps SPARQL-tjeneste](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste) for hvordan du kjører spørringen.

###### Attributter, tidligere_navn

<table>
<tr><th>Attributt</th>
    <th>Type</th>
    <th>Beskrivelse</th>
    <th>Multiplisitet</th>
</tr>
<tr>
    <td>id</td>
    <td>UUID</td>
    <td>Globalt unik identifikator for tidligere_navn-elementet</td>
    <td>1</td>
</tr>
<tr>
    <td>kode</td>
    <td>String</td>
    <td>Lokalt unik identifikator for tidligere_navn-elementet</td>
    <td>1</td>
</tr>
<tr>
    <td>uri</td>
    <td>URI</td>
    <td>Globalt unik URL-basert identifikator for tidligere_navn-elementet</td>
    <td>1</td>
</tr>
<tr>
    <td>url-data</td>
    <td>URI</td>
    <td>Unik URL-basert lenke til detaljert informasjon om tidligere_navn-elementet</td>
    <td>1</td>
</tr>
<tr>
    <td>tittel</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>Tidligere_navn-elementets tittel</td>
    <td>1..*</td>
</tr>
<tr>
    <td>grep-type</td>
    <td>URI</td>
    <td>Angir typen til "tidligere_navn"</td>
    <td>1</td>
</tr>
<tr>
    <td>status</td>
    <td>URI</td>
    <td>Angir om semesteret er "publisert" (er gjeldende/gyldig) eller "utgått"</td>
    <td>1</td>
</tr>
<tr>
    <td>sist-endret</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td><td>Angir når det sist ble gjort endringer i datagrunnlaget til tidligere_navn-elementet</td>
    <td>1</td>
</tr>
<tr>
    <td>tidligere-navn-for</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Referanseobjekt</a></td>
    <td>Referanse til objekt av typen [[utdanningsprogram|type_utdanningsprogram]], [[programomraade|type_programomraade]] eller [[merknad|type_merknad]] som dette er tidligere navn for</td>
    <td>1</td>
</tr>
</table>