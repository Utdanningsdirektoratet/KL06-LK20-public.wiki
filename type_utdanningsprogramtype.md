> - Denne siden er en del av 
>    - [[Mer i dybden]]
>    - [[Liste over alle typene i Grep]]
> - Se også ordliste-oppslag på [[utdanningsprogramtype]]
> - English version: [[utdanningsprogramtype|eng_type_utdanningsprogramtype]]

<a name="utdanningsprogramtype"></a>
# 1. utdanningsprogramtype
###### Beskrivelse | Description
- @no kategori av utdanningsprogram: studieforberedende utdanningsprogram eller yrkesfaglig utdanningsprogram
- @en category of education programme: programme for general studies or vocational education programme

Forekomster av denne grep-typen: Se <a href="https://data.udir.no/kl06/v201906/utdanningsprogramtype">json-array</a>.

###### Eksempel
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/utdanningsprogramtype/utdanningsprogramtype_studieforberedende
```
Svaret (forkortet, «…» markerer utelatt innhold):
```json
{
  "kode": "utdanningsprogramtype_studieforberedende",
  "uri": "http://psi.udir.no/kl06/utdanningsprogramtype_studieforberedende",
  "url-data": "https://data.udir.no/kl06/v201906/utdanningsprogramtype/utdanningsprogramtype_studieforberedende",
  "beskrivelse": [
    {
      "spraak": "default",
      "verdi": "Studieforberedende utdanningsprogram"
    },
    "…"
  ],
  "grep-type": "http://psi.udir.no/ontologi/kl06/utdanningsprogramtype",
  "status": "https://data.udir.no/kl06/v201906/status/status_publisert",
  "kortform": [
    {
      "spraak": "default",
      "verdi": "ST"
    },
    "…"
  ],
  …
}
```

###### I SPARQL
Grep-typen er `u:utdanningsprogramtype` (`http://psi.udir.no/ontologi/kl06/utdanningsprogramtype`). De ti første forekomstene:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?kode ?beskrivelse WHERE {
  ?x a u:utdanningsprogramtype ;
     u:kode ?kode .
  OPTIONAL { ?x u:beskrivelse ?beskrivelse FILTER(lang(?beskrivelse) = "default") }
} ORDER BY ?kode LIMIT 10
```
Se [Greps SPARQL-tjeneste](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste) for hvordan du kjører spørringen.

###### Attributter, utdanningsprogramtype

<table>
<tr><th>Attributt</th>
    <th>Type</th>
    <th>Beskrivelse</th>
    <th>Multiplisitet</th>
</tr>

<tr><td>id</td>
    <td>UUID</td>
    <td>Globalt unik identifikator for utdanningsprogramtype-forekomsten</td>
    <td>1</td>
</tr>
<tr><td>kode</td>
    <td>String</td>
    <td>Lokalt unik identifikator for utdanningsprogramtype-forekomsten</td>
    <td>1</td>
</tr>
<tr><td>uri</td>
    <td>URI</td>
    <td>Unik URL-basert identifikator for utdanningsprogramtype-forekomsten</td>
    <td>1</td>
</tr>
<tr><td>url-data</td>
    <td>URI</td>
    <td>Unik URL-basert lenke til detaljert informasjon om utdanningsprogramtype-forekomsten</td>
    <td>1</td>
</tr>
<tr><td>beskrivelse</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>utdanningsprogramtype-forekomstens tittel</td>
    <td>1..*</td>
</tr>
<tr><td>kortform</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>utdanningsprogramtype-forekomstens kortform av tittel</td>
    <td>0..*</td>
</tr>
<tr><td>grep-type</td>
    <td>URI</td>
    <td>Angir typen til "utdanningsprogramtype"</td>
    <td>1</td>
</tr>
<tr><td>sist-endret</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td>
    <td>Angir når det sist ble gjort endringer i datagrunnlaget til utdanningsprogramtype-forekomsten</td>
    <td>1</td>
</tr>

<tr><td>gyldig-fra</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td><td>Egenskap for utdanningsprogramtype for å angi fra hvilken dato den er gyldig</td><td>0..1</td></tr>

<tr><td>gyldig-til</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td><td>Egenskap for utdanningsprogramtype for å angi siste dato den er gyldig</td><td>0..1</td></tr>

<tr>
    <td>rekkefoelge</td>
    <td>Int</td>
    <td>Angir plass i rekkefølgen når elementet listes sammen med andre av samme type</td>
    <td>1</td>
</tr>
<tr>
    <td>status</td>
    <td>URI</td>
    <td>Angir om utdanningsprogramtype er "publisert" (er gjeldende/gyldig) eller "utgått"</td>
    <td>1</td>
</tr>
</table>