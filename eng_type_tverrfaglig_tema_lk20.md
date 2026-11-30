> - This page is part of
>    - [[More in depth|engMer-i-dybden]]
>    - [[List of all types / classes in Grep|engListe-over-alle-typene-i-Grep]]
> - Norwegian version: [[tverrfaglig_tema_lk20|type_tverrfaglig_tema_lk20]]

<a name="tverrfaglig_tema_lk20"></a>
# 1. tverrfaglig_tema_lk20 | interdisciplinary_topic_lk20<sup>@eng</sup>
###### Description
topic prioritised across subjects: public health and life skills, democracy and citizenship, or sustainable development <a href="https://data.udir.no/kl06/v201906/tverrfaglige-temaer-lk20">List of instances of tverrfaglig_tema_lk20</a>.

**Note:** The topics occur in the curricula where they are relevant for the subject, and then have their own subject-specific description. The concept exists only in LK20.

###### Example
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/tverrfaglige-temaer-lk20/TT1
```
The response (abbreviated, "…" marks omitted content):
```json
{
  "kode": "TT1",
  "uri": "http://psi.udir.no/kl06/TT1",
  "url-data": "https://data.udir.no/kl06/v201906/tverrfaglige-temaer-lk20/TT1",
  "tittel": [
    {
      "spraak": "default",
      "verdi": "Folkehelse og livsmestring"
    },
    "…"
  ],
  "grep-type": "http://psi.udir.no/ontologi/kl06/tverrfaglig_tema_lk20",
  "status": "https://data.udir.no/kl06/v201906/status/status_publisert",
  …
}
```

###### In SPARQL
The grep-type is `u:tverrfaglig_tema_lk20` (`http://psi.udir.no/ontologi/kl06/tverrfaglig_tema_lk20`). The first ten instances:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?kode ?tittel WHERE {
  ?x a u:tverrfaglig_tema_lk20 ;
     u:kode ?kode .
  OPTIONAL { ?x u:tittel ?tittel FILTER(lang(?tittel) = "default") }
} ORDER BY ?kode LIMIT 10
```
See [Grep's SPARQL service](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste) (in Norwegian) for how to run the query.

###### Properties, tverrfaglig_tema_lk20

<table>
<tr>
    <th>Property</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>
<tr>
    <td>lenke-til-beskrivelse</td>
    <td>URL</td>
    <td>URL to a web page on udir.no about the interdisciplinary topic (currently not in use, the value is <code>null</code>)</td>
    <td>0..1</td>
</tr>
<tr>
    <td>rekkefoelge</td>
    <td>Int</td>
    <td>Indicates position in the order when listed together with the other interdisciplinary topics</td>
    <td>1</td>
</tr>
<tr>
    <td>id</td>
    <td>UUID</td>
    <td>Globally unique identifier for the interdisciplinary topic</td>
    <td>1</td>
</tr>
<tr>
    <td>kode</td>
    <td>String</td>
    <td>Locally unique identifier for the interdisciplinary topic</td>
    <td>1</td>
</tr>
<tr>
    <td>uri</td>
    <td>URI</td>
    <td>Globally unique URL-based identifier for the interdisciplinary topic</td>
    <td>1</td>
</tr>
<tr>
    <td>url-data</td>
    <td>URI</td>
    <td>Unique URL-based link to detailed information about the interdisciplinary topic</td>
    <td>1</td>
</tr>
<tr>
    <td>tittel</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>The interdisciplinary topic's title</td>
    <td>1..*</td>
</tr>
<tr>
    <td>grep-type</td>
    <td>URI</td>
    <td>Specifies the type to be "tverrfaglig_tema_lk20"</td>
    <td>1</td>
</tr>
<tr>
    <td>status</td>
    <td>URI</td>
    <td>Indicates whether the interdisciplinary topic is "publisert" (published) or "utgått" (expired)</td>
    <td>1</td>
</tr>
<tr>
    <td>sist-endret</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Timestamp</a></td>
    <td>Indicates when changes were last made to the data basis for the interdisciplinary topic</td>
    <td>1</td>
</tr>
</table>
