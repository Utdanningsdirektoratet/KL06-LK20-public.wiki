> - Denne siden er en del av 
>    - [[Mer i dybden]]
>    - [[Liste over alle typene i Grep]]
> - Se også ordliste-oppslag på [[programområdetype]]
> - English version: [[programomraadetype|eng_type_programomraadetype]]

<a name="programomraadetype"></a>
# 1. programomraadetype
###### Beskrivelse | Description
- @no kategori av programområde: bedrift (lærling), skole (elev) eller særløp
- @en category of programme area: company (apprentice), school (pupil) or special pathway (særløp)

Forekomster av denne grep-typen: Se <a href="https://data.udir.no/kl06/v201906/programomraadetype">json-array</a>.

###### Eksempel
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/programomraadetype/programomraadetype_bedrift
```
Svaret (forkortet, «…» markerer utelatt innhold):
```json
{
  "kode": "programomraadetype_bedrift",
  "uri": "http://psi.udir.no/kl06/programomraadetype_bedrift",
  "url-data": "https://data.udir.no/kl06/v201906/programomraadetype/programomraadetype_bedrift",
  "beskrivelse": [
    {
      "spraak": "default",
      "verdi": "Bedrift(Lærling)"
    },
    "…"
  ],
  "grep-type": "http://psi.udir.no/ontologi/kl06/programomraadetype",
  "status": "https://data.udir.no/kl06/v201906/status/status_publisert",
  …
}
```

###### I SPARQL
Grep-typen er `u:programomraadetype` (`http://psi.udir.no/ontologi/kl06/programomraadetype`). De ti første forekomstene:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?kode ?beskrivelse WHERE {
  ?x a u:programomraadetype ;
     u:kode ?kode .
  OPTIONAL { ?x u:beskrivelse ?beskrivelse FILTER(lang(?beskrivelse) = "default") }
} ORDER BY ?kode LIMIT 10
```
Se [Greps SPARQL-tjeneste](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste) for hvordan du kjører spørringen.

###### Attributter, programomraadetype

<table>
<tr><th>Attributt</th>
    <th>Type</th>
    <th>Beskrivelse</th>
    <th>Multiplisitet</th>
</tr>

<tr><td>id</td>
    <td>UUID</td>
    <td>Globalt unik identifikator for programomraadetype-forekomsten</td>
    <td>1</td>
</tr>
<tr><td>kode</td>
    <td>String</td>
    <td>Lokalt unik identifikator for programomraadetype-forekomsten</td>
    <td>1</td>
</tr>
<tr><td>uri</td>
    <td>URI</td>
    <td>Unik URL-basert identifikator for programomraadetype-forekomsten</td>
    <td>1</td>
</tr>
<tr><td>url-data</td>
    <td>URI</td>
    <td>Unik URL-basert lenke til detaljert informasjon om programomraadetype-forekomsten</td>
    <td>1</td>
</tr>
<tr><td>beskrivelse</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>programomraadetype-forekomstens tittel</td>
    <td>1..*</td>
</tr>
<tr><td>kortform</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>programomraadetype-forekomstens kortform av tittel (foreløpig ikke i bruk)</td>
    <td>0..*</td>
</tr>
<tr><td>grep-type</td>
    <td>URI</td>
    <td>Angir typen til "programomraadetype"</td>
    <td>1</td>
</tr>
<tr><td>sist-endret</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td>
    <td>Angir når det sist ble gjort endringer i datagrunnlaget til programomraadetype-forekomsten</td>
    <td>1</td>
</tr>

<tr><td>gyldig-fra</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td><td>Egenskap for programomraadetype for å angi fra hvilken dato den er gyldig</td><td>0..1</td></tr>

<tr><td>gyldig-til</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td><td>Egenskap for programomraadetype for å angi siste dato den er gyldig</td><td>0..1</td></tr>

<tr>
    <td>rekkefoelge</td>
    <td>Int</td>
    <td>Angir plass i rekkefølgen når elementet listes sammen med andre av samme type</td>
    <td>1</td>
</tr>
<tr>
    <td>status</td>
    <td>URI</td>
    <td>Angir om programomraadetype er "publisert" (er gjeldende/gyldig) eller "utgått"</td>
    <td>1</td>
</tr>
</table>