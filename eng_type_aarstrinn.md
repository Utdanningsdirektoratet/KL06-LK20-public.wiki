> - This page is part of
>    - [[More in depth|engMer-i-dybden]]
>    - [[List of all types / classes in Grep|engListe-over-alle-typene-i-Grep]]
> - Norwegian version: [[aarstrinn|type_aarstrinn]]
> - See also glossary lookup on [[årstrinn]]<sup>@nob</sup>

<!-- <br>&#128679; &#128679; &#128679; This page is not finished...  &#128679; &#128679; &#128679;
-->

<a name="aarstrinn"></a>
# 1. aarstrinn | year-level<sup>@eng</sup>
###### Description
educational level that indicates progression through the 13 years of primary and secondary education <a href="https://data.udir.no/kl06/v201906/aarstrinn/">See list of instances of year-level</a>.

**Note:** A year level is a level in the education, not necessarily which year the pupil is in the course of education. Example: vg3 can be taken over several years.

###### Example
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/semester/aarstrinn1
```
The response (abbreviated, "…" marks omitted content):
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

###### In SPARQL
The grep-type is `u:aarstrinn` (`http://psi.udir.no/ontologi/kl06/aarstrinn`). The first ten instances:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?kode ?tittel WHERE {
  ?x a u:aarstrinn ;
     u:kode ?kode .
  OPTIONAL { ?x u:tittel ?tittel FILTER(lang(?tittel) = "default") }
} ORDER BY ?kode LIMIT 10
```
See [Grep's SPARQL service](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste) (in Norwegian) for how to run the query.

###### Properties, aarstrinn

<table>
<tr><th>Property</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>
<tr>
    <td>id</td>
    <td>URI</td>
    <td>Globally unique identifier for the year level</td>
    <td>1</td>
</tr>
<tr>
    <td>kode</td>
    <td>String</td>
    <td>Locally unique identifier for the year level</td>
    <td>1</td>
</tr>
<tr>
    <td>uri</td>
    <td>URI</td>
    <td>Globally unique URL-based identifier for the year level</td>
    <td>1</td>
</tr>
<tr>
    <td>url-data</td>
    <td>URI</td>
    <td>Unique URL-based link to detailed information about the year level</td>
    <td>1</td>
</tr>
<tr>
    <td>kortform</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>Short form of the title of the year level</td>
    <td>1..*</td>
</tr>
<tr>
    <td>tittel</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>The year level's title</td>
    <td>1..*</td>
</tr>
<tr>
    <td>grep-type</td>
    <td>URI</td>
    <td>Specifies the type to be "year level"</td>
    <td>1</td>
</tr>
<tr>
    <td>status</td>
    <td>URI</td>
    <td>Indicates whether the year level is "publisert" (published) or "utgått" (expired)</td>
    <td>1</td>
</tr>
<tr>
    <td>numerisk-verdi</td>
    <td>Int</td>
    <td>Number that indicates the position of the year level in an order by level (see [[Numerisk verdi for aarstrinn tatt i bruk|Numerisk-verdi-for-aarstrinn-tatt-i-bruk]], in Norwegian)</td>
    <td>1</td>
</tr>
<tr>
    <td>rekkefoelge</td>
    <td>Int</td>
    <td>Indicates position in the order when the element is listed together with others of the same type</td>
    <td>1</td>
</tr>
<tr>
    <td>gyldig-fra</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Timestamp</a></td>
    <td>Property for the year level to indicate from which date it is valid</td>
    <td>0..1</td>
</tr>
<tr>
    <td>gyldig-til</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Timestamp</a></td>
    <td>Property for the year level to indicate the last date it is valid</td>
    <td>0..1</td>
</tr>
<tr>
    <td>sist-endret</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Timestamp</a></td>
    <td>Indicates when changes were last made to the data basis for the year level</td>
    <td>1</td>
</tr>
</table>