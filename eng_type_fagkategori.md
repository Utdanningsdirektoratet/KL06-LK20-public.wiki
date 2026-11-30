> - This page is part of
>    - [[More in depth|engMer-i-dybden]]
>    - [[List of all types / classes in Grep|engListe-over-alle-typene-i-Grep]]
> - See also glossary lookup on [[fagkategori]]

<a name="fagkategori"></a>
# 1. fagkategori | subject-category<sup>@eng</sup>
###### Description 
academic content category for statistical purposes that groups subject areas

**Note:** Example: aesthetic subjects. The subject areas are below the subject categories (see the property "fagkategori").

Instances of this grep-type: <a href="https://data.udir.no/kl06/v201906/fagkategorier">https://data.udir.no/kl06/v201906/fagkategorier</a>.

###### Example
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/fagkategorier/FKAT100
```
The response (abbreviated, "…" marks omitted content):
```json
{
  "kode": "FKAT100",
  "uri": "http://psi.udir.no/kl06/FKAT100",
  "url-data": "https://data.udir.no/kl06/v201906/fagkategorier/FKAT100",
  "tittel": [
    {
      "spraak": "default",
      "verdi": "Estetiske fag"
    },
    "…"
  ],
  "grep-type": "http://psi.udir.no/ontologi/kl06/fagkategori",
  "status": "https://data.udir.no/kl06/v201906/status/status_publisert",
  …
}
```

###### In SPARQL
The grep-type is `u:fagkategori` (`http://psi.udir.no/ontologi/kl06/fagkategori`). The first ten instances:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?kode ?tittel WHERE {
  ?x a u:fagkategori ;
     u:kode ?kode .
  OPTIONAL { ?x u:tittel ?tittel FILTER(lang(?tittel) = "default") }
} ORDER BY ?kode LIMIT 10
```
See [Grep's SPARQL service](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste) (in Norwegian) for how to run the query.

###### Properties, fagkategori

<table>
<tr><th>Property</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>

<tr><td>id</td>
    <td>UUID</td>
    <td>Globally unique identifier for the subject category</td>
    <td>1</td>
</tr>
<tr><td>kode (code<sup>@eng</sup>)</td>
    <td>String</td>
    <td>Locally unique identifier for the subject category</td>
    <td>1</td>
</tr>
<tr><td>url-data</td>
    <td>URI</td>
    <td>Unique URL-based link to detailed information about the subject category</td>
    <td>1</td>
</tr>
<tr><td>tittel (title<sup>@eng</sup>)</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a><sup>@nob</sup></td>
    <td>Title of the subject category</td>
    <td>1..*</td>
</tr>
<tr><td>grep-type</td>
    <td>URI</td>
    <td>Specifies the type to be "fagkategori"</td>
    <td>1</td>
</tr>
<tr><td>status</td>
    <td>URI</td>
    <td>Indicates whether the subject category is "publisert" (published<sup>@eng</sup>) or "utgått" ("expired"<sup>@eng</sup>)</td>
    <td>1</td>
</tr>
<tr>
    <td>sist-endret (last-modified<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Timestamp</a><sup>@nob</sup></td>
    <td>Indicates when changes were last made to the data basis for the subject category</td>
    <td>1</td>
</tr>
<tr>
    <td>uri</td>
    <td>URI</td>
    <td>Unique URL-based identifier for the subject category</td>
    <td>1</td>
</tr>
</table>