> - Denne siden er en del av 
>    - [[Mer i dybden]]
>    - [[Liste over alle typene i Grep]]
> - Se også ordliste-oppslag på [[fagområde]]
> - English version: [[fagomraade|eng_type_fagomraade]]

<a name="fagomraade"></a>
# 1. fagomraade
###### Beskrivelse 
faglig innholdskategori for statistisk bruk, som grupperer opplæringsfag og hører under en fagkategori

**Merknad:** Se [[fagkategori|type_fagkategori]].

Forekomster av denne grep-typen: Se <a href="https://data.udir.no/kl06/v201906/fagomraader">json-array</a>.

###### Eksempel
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/fagomraader/FOMR101
```
Svaret (forkortet, «…» markerer utelatt innhold):
```json
{
  "kode": "FOMR101",
  "uri": "http://psi.udir.no/kl06/FOMR101",
  "url-data": "https://data.udir.no/kl06/v201906/fagomraader/FOMR101",
  "tittel": [
    {
      "spraak": "default",
      "verdi": "Andre fag - musikk, dans og drama"
    },
    "…"
  ],
  "grep-type": "http://psi.udir.no/ontologi/kl06/fagomraade",
  "status": "https://data.udir.no/kl06/v201906/status/status_publisert",
  "fagkategori": [
    {
      "kode": "FKAT100",
      "url-data": "https://data.udir.no/kl06/v201906/fagkategorier/FKAT100",
      "tittel": "Estetiske fag"
    }
  ],
  …
}
```

###### I SPARQL
Grep-typen er `u:fagomraade` (`http://psi.udir.no/ontologi/kl06/fagomraade`). De ti første forekomstene:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?kode ?tittel WHERE {
  ?x a u:fagomraade ;
     u:kode ?kode .
  OPTIONAL { ?x u:tittel ?tittel FILTER(lang(?tittel) = "default") }
} ORDER BY ?kode LIMIT 10
```
Se [Greps SPARQL-tjeneste](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste) for hvordan du kjører spørringen.

###### Attributter, fagomraade

<table>
<tr><th>Attributt</th>
    <th>Type</th>
    <th>Beskrivelse</th>
    <th>Multiplisitet</th>
</tr>

<tr><td>id</td>
    <td>UUID</td>
    <td>Globalt unik identifikator for fagområdet</td>
    <td>1</td>
</tr>
<tr><td>kode</td>
    <td>String</td>
    <td>Lokalt unik identifikator for fagområdet</td>
    <td>1</td>
</tr>
<tr><td>uri</td>
    <td>URI</td>
    <td>Unik URL-basert identifikator for fagområdet</td>
    <td>1</td>
</tr>
<tr><td>url-data</td>
    <td>URI</td>
    <td>Unik URL-basert lenke til detaljert informasjon om fagområdet</td>
    <td>1</td>
</tr>
<tr><td>tittel</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>fagområdets tittel</td>
    <td>1..*</td>
</tr>
<tr><td>grep-type</td>
    <td>URI</td>
    <td>Angir typen til "fagomraade"</td>
    <td>1</td>
</tr>
<tr>
    <td>status</td>
    <td>URI</td>
    <td>Angir om fagområdet er "publisert" (er gjeldende/gyldig) eller "utgått"</td>
    <td>1</td>
</tr>
<tr><td>sist-endret</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td>
    <td>Angir når det sist ble gjort endringer i datagrunnlaget til fagområdet</td>
    <td>1</td>
</tr>
<tr>
    <td>fagkategori</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td>
    <td>Referanse til objekter (av grep-typen [[fagkategori|type_fagkategori]]) som hierarkisk angir overordnet fagkategori</td>
    <td>1..*</td>
</tr>

</table>