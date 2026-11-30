> - This page is part of
>    - [[More in depth|engMer-i-dybden]]
>    - [[List of all types / classes in Grep|engListe-over-alle-typene-i-Grep]]
> - Norwegian version: [[grunnleggende_ferdighet_lk20|type_grunnleggende_ferdighet_lk20]]
> - See also glossary lookup on [[grunnleggende ferdighet]]<sup>@nob</sup>

<a name="grunnleggende_ferdighet_lk20"></a>
# 1. grunnleggende_ferdighet_lk20 | basic_skill_lk20<sup>@eng</sup>
###### Description
part of the overall competence in a subject that consists of one of the five skills: reading, writing, numeracy, oral skills and digital skills

**Note:** Source: Udir's framework for basic skills. The basic skills occur in the curricula where they are relevant for the subject, and then have their own subject-specific description. The concept exists only in LK20, and therefore has no common superordinate concept.

Instances of this grep-type: see the <a href="https://data.udir.no/kl06/v201906/grunnleggende-ferdigheter-lk20">json array</a>.

###### Example
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/grunnleggende-ferdigheter-lk20/GF1
```
The response (abbreviated, "…" marks omitted content):
```json
{
  "kode": "GF1",
  "uri": "http://psi.udir.no/kl06/GF1",
  "url-data": "https://data.udir.no/kl06/v201906/grunnleggende-ferdigheter-lk20/GF1",
  "tittel": [
    {
      "spraak": "default",
      "verdi": "Muntlige ferdigheter"
    },
    "…"
  ],
  "grep-type": "http://psi.udir.no/ontologi/kl06/grunnleggende_ferdighet_lk20",
  "status": "https://data.udir.no/kl06/v201906/status/status_publisert",
  …
}
```

###### In SPARQL
The grep-type is `u:grunnleggende_ferdighet_lk20` (`http://psi.udir.no/ontologi/kl06/grunnleggende_ferdighet_lk20`). The first ten instances:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?kode ?tittel WHERE {
  ?x a u:grunnleggende_ferdighet_lk20 ;
     u:kode ?kode .
  OPTIONAL { ?x u:tittel ?tittel FILTER(lang(?tittel) = "default") }
} ORDER BY ?kode LIMIT 10
```
See [Grep's SPARQL service](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste) (in Norwegian) for how to run the query.

###### Properties, grunnleggende_ferdighet_lk20

<table>
<tr><th>Property</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>
<tr>
    <td>lenke-til-beskrivelse</td>
    <td>URI</td>
    <td>URL to the official description of the basic skill (not in use yet)</td>
    <td>1</td>
</tr>
<tr>
    <td>rekkefoelge</td>
    <td>Int</td>
    <td>Its position in the order when listed together with other basic skills</td>
    <td>1</td>
</tr>
<tr>
    <td>id</td>
    <td>UUID</td>
    <td>Globally unique identifier for the basic skill</td>
    <td>1</td>
</tr>
<tr><td>kode</td>
    <td>String</td>
    <td>Locally unique identifier for the basic skill</td>
    <td>1</td>
</tr>
<tr><td>uri</td>
    <td>URI</td>
    <td>Unique URL-based identifier for the basic skill</td>
    <td>1</td>
</tr>
<tr><td>url-data</td>
    <td>URI</td>
    <td>Unique URL-based link to detailed information about the basic skill</td>
    <td>1</td>
</tr>
<tr><td>tittel</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>The title of the basic skill</td>
    <td>1..*</td>
</tr>
<tr><td>grep-type</td>
    <td>URI</td>
    <td>Specifies the type to be "basic skill"</td>
    <td>1</td>
</tr>
<tr>
    <td>status</td>
    <td>URI</td>
    <td>Indicates whether the basic skill is "publisert" (published) or "utgått" (expired)</td>
    <td>1</td>
</tr>
<tr><td>sist-endret</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Timestamp</a></td>
    <td>Indicates when changes were last made to the data basis for the basic skill</td>
    <td>1</td>
</tr>
</table>