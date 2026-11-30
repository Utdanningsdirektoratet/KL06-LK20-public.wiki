> - This page is part of
>    - [[More in depth|engMer-i-dybden]]
>    - [[List of all types / classes in Grep|engListe-over-alle-typene-i-Grep]]
> - Norwegian version: [[trekkordning|type_trekkordning]]
> - See also glossary lookup on [[trekkordning]]<sup>@nob</sup>

<a name="trekkordning"></a>
# 1. trekkordning | draw-system<sup>@eng</sup>
###### Description
arrangement that the curriculum for a subject uses to specify whether only some pupils are drawn for the examination, whether all candidates take the examination, or whether there is no ordinary examination

**Note:** Source: opplæringsforskrifta § 9-28 first paragraph ("it is also specified in the curriculum for each subject whether only some pupils are to be drawn for the examination, or whether all candidates are to take the examination in the subject"). Instances: trekkfag (only some are drawn), obligatorisk (all), ingen eksamen (no examination) and bare særskilt eksamen (only special examination). "Only special examination": the subject has no ordinary examination for pupils, but pupils who get the standpoint grade 1 have the right to a special examination, also in subjects where an examination is not usually held (§ 9-38 second paragraph). How many pupils are drawn at each level and education programme is set out in §§ 9-29 to 9-31.

Instances of this grep-type: see the <a href="https://data.udir.no/kl06/v201906/trekkordninger">json array</a>.

###### Example
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/trekkordninger/trekkordning_1
```
The response (abbreviated, "…" marks omitted content):
```json
{
  "kode": "trekkordning_1",
  "uri": "http://psi.udir.no/kl06/trekkordning_1",
  "url-data": "https://data.udir.no/kl06/v201906/trekkordninger/trekkordning_1",
  "tittel": [
    {
      "spraak": "default",
      "verdi": "Ingen eksamen"
    },
    "…"
  ],
  "grep-type": "http://psi.udir.no/ontologi/kl06/trekkordning",
  "status": "https://data.udir.no/kl06/v201906/status/status_publisert",
  …
}
```

###### In SPARQL
The grep-type is `u:trekkordning` (`http://psi.udir.no/ontologi/kl06/trekkordning`). The first ten instances:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?kode ?tittel WHERE {
  ?x a u:trekkordning ;
     u:kode ?kode .
  OPTIONAL { ?x u:tittel ?tittel FILTER(lang(?tittel) = "default") }
} ORDER BY ?kode LIMIT 10
```
See [Grep's SPARQL service](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste) (in Norwegian) for how to run the query.

###### Properties, trekkordning

<table>
<tr><th>Property</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>

<tr><td>id</td>
    <td>UUID</td>
    <td>Globally unique identifier for the draw arrangement</td>
    <td>1</td>
</tr>
<tr><td>kode</td>
    <td>String</td>
    <td>Locally unique identifier for the draw arrangement</td>
    <td>1</td>
</tr>
<tr><td>url-data</td>
    <td>URI</td>
    <td>Unique URL-based link to detailed information about the draw arrangement</td>
    <td>1</td>
</tr>
<tr><td>uri</td>
    <td>URI</td>
    <td>Unique URL-based identifier for the draw arrangement</td>
    <td>1</td>
</tr>
<tr><td>tittel</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>The draw arrangement's title</td>
    <td>1..*</td>
</tr>
<tr><td>grep-type</td>
    <td>URI</td>
    <td>Specifies the type to be "draw arrangement"</td>
    <td>1</td>
</tr>
<tr><td>status</td>
    <td>URI</td>
    <td>Indicates whether the draw arrangement is "publisert" (published) or "utgått" (expired)</td>
    <td>1</td>
</tr>
<tr><td>sist-endret</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Timestamp</a></td>
    <td>Indicates when changes were last made to the data basis for the draw arrangement</td>
    <td>1</td>
</tr>
<tr>
    <td>gyldig-fra</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Timestamp</a></td>
    <td>Property for the draw arrangement to indicate from which date it is valid</td>
    <td>0..1</td>
</tr>
<tr>
    <td>gyldig-til</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Timestamp</a></td>
    <td>Property for the draw arrangement to indicate the last date it is valid</td>
    <td>0..1</td>
</tr>
<tr>
    <td>kortform</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>Short form of title (currently not in use, so the array is empty)</td>
    <td>0..*</td>
</tr>
<tr>
    <td>rekkefoelge</td>
    <td>Int</td>
    <td>Indicates position in the order when the element is listed together with others of the same type</td>
    <td>1</td>
</tr>
</table>