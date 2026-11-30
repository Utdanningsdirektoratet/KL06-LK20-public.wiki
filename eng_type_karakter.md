> - This page is part of
>    - [[More in depth|engMer-i-dybden]]
>    - [[List of all types / classes in Grep|engListe-over-alle-typene-i-Grep]]
> - See also glossary lookup on [[karakter]]


<a name="karakter"></a>
# 1. karakter (grade-expression<sup>@eng</sup>)
###### Description
individual expression within an expression of assessment that can be entered in the documentation of education <a href="https://data.udir.no/kl06/v201906/karakterer">See list of instances of grades</a>.

**Note:** Examples: "PASSED", "FIVE", "FAILED". The type is used by other systems, such as the authority register, and not by Grep itself.

###### Example
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/karakterer/karakter_vo
```
The response (abbreviated, "…" marks omitted content):
```json
{
  "kode": "karakter_vo",
  "uri": "http://psi.udir.no/kl06/karakter_vo",
  "url-data": "https://data.udir.no/kl06/v201906/karakterer/karakter_vo",
  "tittel": [
    {
      "spraak": "default",
      "verdi": "Vurdert etter individuell opplæringsplan"
    },
    "…"
  ],
  "grep-type": "http://psi.udir.no/ontologi/kl06/karakter",
  "status": "https://data.udir.no/kl06/v201906/status/status_publisert",
  "kortform": [
    {
      "spraak": "default",
      "verdi": "VO"
    },
    "…"
  ],
  "gyldig-fra": "2024-04-09T00:00:00",
  …
}
```

###### In SPARQL
The grep-type is `u:karakter` (`http://psi.udir.no/ontologi/kl06/karakter`). The first ten instances:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?kode ?tittel WHERE {
  ?x a u:karakter ;
     u:kode ?kode .
  OPTIONAL { ?x u:tittel ?tittel FILTER(lang(?tittel) = "default") }
} ORDER BY ?kode LIMIT 10
```
See [Grep's SPARQL service](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste) (in Norwegian) for how to run the query.

###### Properties, karakter

<table>
<tr><th>Property</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>
<tr>
    <td>id</td>
    <td>UUID</td>
    <td>Globally unique identifier for the grade expression</td>
    <td>1</td>
</tr>
<tr>
    <td>kode</td>
    <td>String</td>
    <td>Locally unique identifier for the grade expression</td>
    <td>1</td>
</tr>
<tr>
    <td>uri</td>
    <td>URI</td>
    <td>Globally unique URL-based identifier for the grade expression</td>
    <td>1</td>
</tr>
<tr>
    <td>url-data</td>
    <td>URI</td>
    <td>Globally unique URL-based link to detailed information about the grade expression</td>
    <td>1</td>
</tr>
<tr>
    <td>tittel</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>The title of the grade expression</td>
    <td>1..*</td>
</tr>
<tr>
    <td>grep-type</td>
    <td>URI</td>
    <td>Specifies the type to be "karakter"</td>
    <td>1</td>
</tr>
<tr>
    <td>kortform (short form<sup>@eng</sup>)</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>The short form of the grade expression's title</td>
    <td>1..*</td>
</tr>
<tr>
    <td>gyldig-fra</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Timestamp</a></td>
    <td>Property for the grade expression to indicate from which date it is valid</td>
    <td>0..1</td>
</tr>
<tr>
    <td>gyldig-til</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Timestamp</a></td>
    <td>Property for the grade expression to indicate the last date it is valid</td>
    <td>0..1</td>
</tr>
<tr>
    <td>sist-endret</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Timestamp</a></td>
    <td>Indicates when changes were last made to the data basis for the grade expression</td>
    <td>1</td>
</tr>
<tr>
    <td>status</td>
    <td>URI</td>
    <td>Indicates whether the grade expression is "publisert" (published) or "utgått" (expired)</td>
    <td>1</td>
</tr>
<tr>
    <td>rekkefoelge</td>
    <td>Int</td>
    <td>Indicates position in the order when the element is listed together with others of the same type</td>
    <td>1</td>
</tr>
</table>
