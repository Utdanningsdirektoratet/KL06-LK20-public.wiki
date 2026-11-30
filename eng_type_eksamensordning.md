> - This page is part of
>    - [[More in depth|engMer-i-dybden]]
>    - [[List of all types / classes in Grep|engListe-over-alle-typene-i-Grep]]
> - Norwegian version: [[eksamensordning|type_eksamensordning]]
> - See also glossary lookup on [[eksamensordning]]<sup>@nob</sup>

<a name="eksamensordning"></a>
# 1. eksamensordning | type-of-examination-arrangement<sup>@eng</sup>
###### Description
arrangement that the curriculum for a subject uses to specify which examination form or forms the examination in the subject has, and whether it covers one or more subjects

**Note:** Source: the Norwegian regulation on primary, lower and upper secondary education (opplæringsforskrifta) § 9-28 first paragraph ("the curriculum for each subject specifies which form the examination is to have, and whether the examination covers one or more subjects"). "And" in an arrangement means that all parts are taken, "or" that there is a choice, "ev." that parts may be omitted. "Tverrfaglig" means an examination that covers several subjects (cf. § 9-31); main and secondary language form (hovedmål and sidemål) apply to Norwegian (cf. § 9-30).

Instances of this grep-type: see the <a href="https://data.udir.no/kl06/v201906/eksamensordninger">json array</a>.

###### Example
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/eksamensordninger/eksamensordning_20
```
The response (abbreviated, "…" marks omitted content):
```json
{
  "kode": "eksamensordning_20",
  "uri": "http://psi.udir.no/kl06/eksamensordning_20",
  "url-data": "https://data.udir.no/kl06/v201906/eksamensordninger/eksamensordning_20",
  "tittel": [
    {
      "spraak": "default",
      "verdi": "Skriftlig og muntlig-praktisk"
    },
    "…"
  ],
  "grep-type": "http://psi.udir.no/ontologi/kl06/eksamensordning",
  "status": "https://data.udir.no/kl06/v201906/status/status_publisert",
  …
}
```

###### In SPARQL
The grep-type is `u:eksamensordning` (`http://psi.udir.no/ontologi/kl06/eksamensordning`). The first ten instances:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?kode ?tittel WHERE {
  ?x a u:eksamensordning ;
     u:kode ?kode .
  OPTIONAL { ?x u:tittel ?tittel FILTER(lang(?tittel) = "default") }
} ORDER BY ?kode LIMIT 10
```
See [Grep's SPARQL service](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste) (in Norwegian) for how to run the query.

###### Properties, eksamensordning

<table>
<tr><th>Property</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>

<tr><td>id</td>
    <td>UUID</td>
    <td>Globally unique identifier for the examination arrangement</td>
    <td>1</td>
</tr>
<tr><td>kode</td>
    <td>String</td>
    <td>Locally unique identifier for the examination arrangement</td>
    <td>1</td>
</tr>
<tr><td>uri</td>
    <td>URI</td>
    <td>Unique URL-based identifier for the examination arrangement</td>
    <td>1</td>
</tr>
<tr><td>url-data</td>
    <td>URI</td>
    <td>Unique URL-based link to detailed information about the examination arrangement</td>
    <td>1</td>
</tr>
<tr><td>tittel</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>The examination arrangement's title</td>
    <td>1..*</td>
</tr>
<tr><td>grep-type</td>
    <td>URI</td>
    <td>Specifies the type to be "examination arrangement"</td>
    <td>1</td>
</tr>
<tr><td>status</td>
    <td>URI</td>
    <td>Indicates whether the examination arrangement is "publisert" (published) or "utgått" (expired)</td>
    <td>1</td>
</tr>
<tr><td>sist-endret</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Timestamp</a></td>
    <td>Indicates when changes were last made to the data basis for the examination arrangement</td>
    <td>1</td>
</tr>
<tr>
    <td>gyldig-fra</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Timestamp</a></td>
    <td>Property for the examination arrangement to indicate from which date it is valid</td>
    <td>0..1</td>
</tr>
<tr>
    <td>gyldig-til</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Timestamp</a></td>
    <td>Property for the examination arrangement to indicate the last date it is valid</td>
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