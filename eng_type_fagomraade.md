> - This page is part of
>    - [[More in depth|engMer-i-dybden]]
>    - [[List of all types / classes in Grep|engListe-over-alle-typene-i-Grep]]
> - See also glossary lookup on [[fagområde]]<sup>@nob</sup> (subject-area<sup>@eng</sup>)

<a name="fagomraade"></a>
# 1. fagomraade (subject-area<sup>@eng</sup>)
###### Description
academic content category for statistical purposes that groups teaching subjects and belongs to a subject category

**Note:** See [[fagkategori|eng_type_fagkategori]].

Occurrences of this Grep-type: See <a href="https://data.udir.no/kl06/v201906/fagomraader">json-array</a>.

###### Example
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/fagomraader/FOMR101
```
The response (abbreviated, "…" marks omitted content):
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

###### In SPARQL
The grep-type is `u:fagomraade` (`http://psi.udir.no/ontologi/kl06/fagomraade`). The first ten instances:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?kode ?tittel WHERE {
  ?x a u:fagomraade ;
     u:kode ?kode .
  OPTIONAL { ?x u:tittel ?tittel FILTER(lang(?tittel) = "default") }
} ORDER BY ?kode LIMIT 10
```
See [Grep's SPARQL service](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste) (in Norwegian) for how to run the query.

###### Properties, fagomraade

<table>
<tr><th>Property</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>

<tr>
    <td>id</td>
    <td>UUID</td>
    <td>Globally unique identifier for the subject area</td>
    <td>1</td>
</tr>
<tr>
    <td>kode (code<sup>@eng</sup>)</td>
    <td>String</td>
    <td>Locally unique identifier for the subject area</td>
    <td>1</td>
</tr>
<tr>
    <td>url-data</td>
    <td>URI</td>
    <td>Unique URL-based link to detailed information about the subject area</td>
    <td>1</td>
</tr>
<tr>
    <td>tittel (title<sup>@eng</sup>)</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a><sup>@nob</sup></td>
    <td>Title of the subject area</td>
    <td>1..*</td>
</tr>
<tr>
    <td>grep-type</td>
    <td>URI</td>
    <td>Specifies the type to be "fagomraade" (subject area<sup>@eng</sup>)</td>
    <td>1</td>
</tr>

<tr>
    <td>status</td>
    <td>URI</td>
    <td>Indicates whether the subject area is "publisert" (published<sup>@eng</sup>) or "utgått" ("expired"<sup>@eng</sup>)</td>
    <td>1</td>
</tr>
<tr>
    <td>sist-endret (last-modified<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Timestamp</a><sup>@nob</sup></td>
    <td>Indicates when changes were last made to the data basis for the subject area</td>
    <td>1</td>
</tr>
<tr>
    <td>fagkategori (subject category<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Reference to objects (of the Grep type [[fagkategori|eng_type_fagkategori]] (subject-category<sup>@eng</sup>)) which hierarchically indicates an overarching subject category</td>
    <td>1..*</td>
</tr>

<tr>
    <td>uri</td>
    <td>URI</td>
    <td>Unique URL-based identifier for the subject area</td>
    <td>1</td>
</tr>
</table>