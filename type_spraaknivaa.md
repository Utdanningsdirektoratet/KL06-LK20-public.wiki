> - Denne siden er en del av 
>    - [[Mer i dybden]]
>    - [[Liste over alle typene i Grep]]
> - Se også ordliste-oppslag på [[språknivå]]
> - English version: [[spraaknivaa|eng_type_spraaknivaa]]

<a name="språknivå"></a>
# 1. språknivå
###### Beskrivelse 
nivå i et språkfag etter CEFR-rammeverket

**Merknad:** Brukes på fagkoder som er språkfag.

Se også [Common European Framework of Reference for Languages (CEFR), CEFR-levels](https://www.coe.int/en/web/common-european-framework-reference-languages/level-descriptions)

Forekomster av denne grep-typen: Se <a href="https://data.udir.no/kl06/v201906/spraaknivaa">json-array</a>.

###### Eksempel
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/spraaknivaa/spraaknivaa_i
```
Svaret (forkortet, «…» markerer utelatt innhold):
```json
{
  "kode": "spraaknivaa_i",
  "uri": "http://psi.udir.no/kl06/spraaknivaa_i",
  "url-data": "https://data.udir.no/kl06/v201906/spraaknivaa/spraaknivaa_i",
  "tittel": [
    {
      "spraak": "default",
      "verdi": "Nivå I"
    },
    "…"
  ],
  "grep-type": "http://psi.udir.no/ontologi/kl06/spraaknivaa",
  "status": "https://data.udir.no/kl06/v201906/status/status_publisert",
  "cefr": "A1",
  "kortform": [
    {
      "spraak": "default",
      "verdi": "I"
    },
    "…"
  ],
  …
}
```

###### I SPARQL
Grep-typen er `u:spraaknivaa` (`http://psi.udir.no/ontologi/kl06/spraaknivaa`). De ti første forekomstene:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?kode ?tittel WHERE {
  ?x a u:spraaknivaa ;
     u:kode ?kode .
  OPTIONAL { ?x u:tittel ?tittel FILTER(lang(?tittel) = "default") }
} ORDER BY ?kode LIMIT 10
```
Se [Greps SPARQL-tjeneste](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste) for hvordan du kjører spørringen.

###### Attributter, spraaknivaa

<table>
<tr><th>Attributt</th>
    <th>Type</th>
    <th>Beskrivelse</th>
    <th>Multiplisitet</th>
</tr>

<tr><td>id</td>
    <td>UUID</td>
    <td>Globalt unik identifikator for språknivået</td>
    <td>1</td>
</tr>
<tr><td>kode</td>
    <td>String</td>
    <td>Lokalt unik identifikator for språknivået</td>
    <td>1</td>
</tr>
<tr><td>uri</td>
    <td>URI</td>
    <td>Globalt, uri-basert, unik identifikator for språknivået</td>
    <td>1</td>
</tr>
<tr><td>url-data</td>
    <td>URI</td>
    <td>Unik URL-basert lenke til detaljert informasjon om språknivået</td>
    <td>1</td>
</tr>
<tr><td>tittel</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>språknivåets tittel</td>
    <td>1..*</td>
</tr>
<tr><td>grep-type</td>
    <td>URI</td>
    <td>Angir typen til "spraaknivaa"</td>
    <td>1</td>
</tr>
<tr><td>status</td>
    <td>URI</td>
    <td>Angir om språknivået er "publisert" (er gjeldende/gyldig) eller "utgått"</td>
    <td>1</td>
</tr>
<tr><td>sist-endret</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td>
    <td>Angir når det sist ble gjort endringer i datagrunnlaget til språknivået</td>
    <td>1</td>
</tr>
<tr><td>cefr</td>
    <td>String</td>
    <td>Egenskap som angir et nivå etter CEFR-rammeverket, (f.eks "A1")</td>
    <td>1</td>
</tr>
<tr><td>rekkefoelge</td>
    <td>Integer</td>
    <td>Angir rekkefølge nå elementet opptrer med andre av samme type i et array</td>
    <td>1</td>
</tr>
<tr><td>kortform</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>språknivåets kortform av tittel (f.eks "I" og "II")</td>
    <td>1..*</td>
</tr>
<tr>
    <td>gyldig-fra</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td>
    <td>Egenskap for spraaknivaa for å angi fra hvilken dato den er gyldig</td>
    <td>0..1</td>
</tr>
<tr>
    <td>gyldig-til</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td>
    <td>Egenskap for spraaknivaa for å angi siste dato den er gyldig</td>
    <td>0..1</td>
</tr>
</table>