> - This page is part of
>    - [[More in depth|engMer-i-dybden]]
>    - [[List of all types / classes in Grep|engListe-over-alle-typene-i-Grep]]
> - Norwegian version: [[laereplanstruktur|type_laereplanstruktur]]
> - See also glossary lookup on [[laereplanstruktur]]<sup>@nob</sup>

<a name="laereplanstruktur"></a>
# 1. laereplanstruktur | curriculum-structure<sup>@eng</sup>
###### Description
way in which a curriculum (LK20) is structured: by year level or subject (regular) or by modules (module-structured)

Instances of this grep-type: see the <a href="https://data.udir.no/kl06/v201906/laereplanstruktur">json array</a>.

###### Example
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/semester/laereplanstruktur_1
```
The response (abbreviated, "…" marks omitted content):
```json
{
  "kode": "laereplanstruktur_1",
  "uri": "http://psi.udir.no/kl06/laereplanstruktur_1",
  "url-data": "https://data.udir.no/kl06/v201906/semester/laereplanstruktur_1",
  "tittel": [
    {
      "spraak": "default",
      "verdi": "Vanlig"
    },
    "…"
  ],
  "grep-type": "http://psi.udir.no/ontologi/kl06/laereplanstruktur",
  "status": "https://data.udir.no/kl06/v201906/status/status_publisert",
  "kortform": [
    {
      "spraak": "default",
      "verdi": "Vanlig"
    },
    "…"
  ],
  …
}
```

###### In SPARQL
The grep-type is `u:laereplanstruktur` (`http://psi.udir.no/ontologi/kl06/laereplanstruktur`). The first ten instances:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?kode ?tittel WHERE {
  ?x a u:laereplanstruktur ;
     u:kode ?kode .
  OPTIONAL { ?x u:tittel ?tittel FILTER(lang(?tittel) = "default") }
} ORDER BY ?kode LIMIT 10
```
See [Grep's SPARQL service](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste) (in Norwegian) for how to run the query.

###### Properties, laereplanstruktur

<table>
<tr><th>Property</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>

<tr><td>id</td>
    <td>UUID</td>
    <td>Globally unique identifier for the curriculum structure</td>
    <td>1</td>
</tr>
<tr><td>kode</td>
    <td>String</td>
    <td>Locally unique identifier for the curriculum structure</td>
    <td>1</td>
</tr>
<tr><td>uri</td>
    <td>URI</td>
    <td>Unique URL-based identifier for the curriculum structure</td>
    <td>1</td>
</tr>
<tr><td>url-data</td>
    <td>URI</td>
    <td>Unique URL-based link to detailed information about the curriculum structure</td>
    <td>1</td>
</tr>
<tr><td>tittel</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>The curriculum structure's title</td>
    <td>1..*</td>
</tr>
<tr><td>grep-type</td>
    <td>URI</td>
    <td>Specifies the type to be "curriculum structure"</td>
    <td>1</td>
</tr>
<tr><td>sist-endret</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Timestamp</a></td>
    <td>Indicates when changes were last made to the data basis for the curriculum structure</td>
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
    <td>Property for the curriculum structure to indicate from which date it is valid</td>
    <td>0..1</td>
</tr>
<tr>
    <td>gyldig-til</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Timestamp</a></td>
    <td>Property for the curriculum structure to indicate the last date it is valid</td>
    <td>0..1</td>
</tr>
<tr>
    <td>status</td>
    <td>URI</td>
    <td>Indicates whether the curriculum structure is "publisert" (published) or "utgått" (expired)</td>
    <td>1</td>
</tr>
<tr>
    <td>kortform</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>Short form of title</td>
    <td>1..*</td>
</tr>
</table>

###### Some comments on læreplanstruktur (curriculum structure)
> See also [GREPF-2141](GREPF-2141#english) (2023.11.15) "laereplanstruktur" on the page [[Further development|engVidereutvikling]]

This element type was created in connection with the work on [[module-structured curricula|modulstrukturerte læreplaner]] in cooperation with HK-dir (the Norwegian Directorate for Higher Education and Skills). The purpose was to distinguish these from the curricula we already know.

The name of the element that has the code "laereplanstruktur_1", "Vanlig" (regular), is perhaps not the world's best. That is why we have also emphasised that the codes are numbered, so that the titles can change (if needed). Things like "regular" or "normal" tend to get a kind of value-based connotation, and are often weighed against the opposite ("unusual" or "abnormal"). That is not intended, so interpret it in the best sense!

