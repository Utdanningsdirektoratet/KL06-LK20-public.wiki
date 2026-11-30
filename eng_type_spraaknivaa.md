> - This page is part of
>    - [[More in depth|engMer-i-dybden]]
>    - [[List of all types / classes in Grep|engListe-over-alle-typene-i-Grep]]
> - Norwegian version: [[spraaknivaa|type_spraaknivaa]]
> - See also glossary lookup on [[språknivå]]<sup>@nob</sup>

<a name="språknivå"></a>
# 1. språknivå | language-level<sup>@eng</sup>
###### Description
level in a language subject according to the CEFR framework

**Note:** Used on subject codes that are language subjects.

See also [Common European Framework of Reference for Languages (CEFR), CEFR-levels](https://www.coe.int/en/web/common-european-framework-reference-languages/level-descriptions)

Instances of this grep-type: see the <a href="https://data.udir.no/kl06/v201906/spraaknivaa">json array</a>.

###### Example
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/spraaknivaa/spraaknivaa_i
```
The response (abbreviated, "…" marks omitted content):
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

###### In SPARQL
The grep-type is `u:spraaknivaa` (`http://psi.udir.no/ontologi/kl06/spraaknivaa`). The first ten instances:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?kode ?tittel WHERE {
  ?x a u:spraaknivaa ;
     u:kode ?kode .
  OPTIONAL { ?x u:tittel ?tittel FILTER(lang(?tittel) = "default") }
} ORDER BY ?kode LIMIT 10
```
See [Grep's SPARQL service](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste) (in Norwegian) for how to run the query.

###### Properties, spraaknivaa

<table>
<tr><th>Property</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>

<tr><td>id</td>
    <td>UUID</td>
    <td>Globally unique identifier for the language level</td>
    <td>1</td>
</tr>
<tr><td>kode</td>
    <td>String</td>
    <td>Locally unique identifier for the language level</td>
    <td>1</td>
</tr>
<tr><td>uri</td>
    <td>URI</td>
    <td>Globally unique, URI-based identifier for the language level</td>
    <td>1</td>
</tr>
<tr><td>url-data</td>
    <td>URI</td>
    <td>Unique URL-based link to detailed information about the language level</td>
    <td>1</td>
</tr>
<tr><td>tittel</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>The language level's title</td>
    <td>1..*</td>
</tr>
<tr><td>grep-type</td>
    <td>URI</td>
    <td>Specifies the type to be "language level"</td>
    <td>1</td>
</tr>
<tr><td>status</td>
    <td>URI</td>
    <td>Indicates whether the language level is "publisert" (published) or "utgått" (expired)</td>
    <td>1</td>
</tr>
<tr><td>sist-endret</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Timestamp</a></td>
    <td>Indicates when changes were last made to the data basis for the language level</td>
    <td>1</td>
</tr>
<tr><td>cefr</td>
    <td>String</td>
    <td>Property that indicates a level according to the CEFR framework (e.g. "A1")</td>
    <td>1</td>
</tr>
<tr><td>rekkefoelge</td>
    <td>Integer</td>
    <td>Indicates the order when the element occurs together with others of the same type in an array</td>
    <td>1</td>
</tr>
<tr><td>kortform</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>Short form of the title of the language level (e.g. "I" and "II")</td>
    <td>1..*</td>
</tr>
<tr>
    <td>gyldig-fra</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Timestamp</a></td>
    <td>Property for the language level to indicate from which date it is valid</td>
    <td>0..1</td>
</tr>
<tr>
    <td>gyldig-til</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Timestamp</a></td>
    <td>Property for the language level to indicate the last date it is valid</td>
    <td>0..1</td>
</tr>
</table>