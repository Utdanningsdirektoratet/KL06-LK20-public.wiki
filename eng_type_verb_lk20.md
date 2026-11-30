> - This page is part of
>    - [[More in depth|engMer-i-dybden]]
>    - [[List of all types / classes in Grep|engListe-over-alle-typene-i-Grep]]
> - Norwegian version: [[verb_lk20|type_verb_lk20]]
> - See also glossary lookup on [[verb]]<sup>@nob</sup>

<!-- <br>&#128679; &#128679; &#128679; This page is not finished...  &#128679; &#128679; &#128679;
-->

<a name="verb_lk20"></a>
# 1. verb_lk20 | verb_lk20<sup>@eng</sup>
###### Description
part of a curriculum that expresses the application of knowledge and skills <a href="https://data.udir.no/kl06/v201906/verb-lk20">See list of instances of verb_lk20</a>.

**Note:** In the curriculum presentation on udir.no the verbs are shown as a glossary for selected verbs in the competence aims of the curriculum. The concept exists only in LK20, and therefore has no common superordinate concept.

###### Example
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/verb-lk20/VERB20
```
The response (abbreviated, "…" marks omitted content):
```json
{
  "kode": "VERB20",
  "uri": "http://psi.udir.no/kl06/VERB20",
  "url-data": "https://data.udir.no/kl06/v201906/verb-lk20/VERB20",
  "tittel": [
    {
      "spraak": "default",
      "verdi": "Analysere"
    },
    "…"
  ],
  "beskrivelse": [
    {
      "spraak": "default",
      "verdi": "<p>Å analysere er å undersøke en sak, en gjenstand eller et begrep for å få avdekket et budskap eller en menin…"
    },
    "…"
  ],
  "grep-type": "http://psi.udir.no/ontologi/kl06/verb_lk20",
  "status": "https://data.udir.no/kl06/v201906/status/status_publisert",
  "globalt-verb": true,
  …
}
```

###### In SPARQL
The grep-type is `u:verb_lk20` (`http://psi.udir.no/ontologi/kl06/verb_lk20`). The first ten instances:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?kode ?tittel WHERE {
  ?x a u:verb_lk20 ;
     u:kode ?kode .
  OPTIONAL { ?x u:tittel ?tittel FILTER(lang(?tittel) = "default") }
} ORDER BY ?kode LIMIT 10
```
See [Grep's SPARQL service](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste) (in Norwegian) for how to run the query.

###### Properties, verb_lk20

<table>
<tr>
<th>Property</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>
<tr>
    <td>beskrivelse</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>Descriptive text that explains what the verb means in the context of the curriculum.</td>
    <td>1..*</td>
</tr>
<tr>
    <td><a name="globalt-verb"></a>globalt-verb</td>
    <td>Boolean</td>
    <td>Indicates whether the description text is valid ("true") for all of type laereplan_lk20. If "false", it means that the description applies only in the context of the curriculum given in the attribute "<a href="#tilhoerer-laereplan">tilhoerer-laereplan</a>"</td>
    <td>1</td>
</tr>
<tr>
    <td>id</td>
    <td>UUID</td>
    <td>Globally unique identifier for the verb</td>
    <td>1</td>
</tr>
<tr>
    <td>kode</td>
    <td>String</td>
    <td>Locally unique identifier for the verb</td>
    <td>1</td>
</tr>
<tr>
    <td>uri</td>
    <td>URI</td>
    <td>Globally unique URL-based identifier for the verb</td>
    <td>1</td>
</tr>
<tr>
    <td>url-data</td>
    <td>URI</td>
    <td>Unique URL-based link to detailed information about the verb</td>
    <td>1</td>
</tr>
<tr>
    <td>tittel</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>The verb's title</td>
    <td>1..*</td>
</tr>
<tr>
    <td>grep-type</td>
    <td>URI</td>
    <td>Specifies the type to be "verb_lk20"</td>
    <td>1</td>
</tr>
<tr>
    <td>status</td>
    <td>URI</td>
    <td>Indicates whether the verb is "publisert" (published) or "utgått" (expired)</td>
    <td>1</td>
</tr>
<tr>
    <td>sist-endret</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Timestamp</a></td><td>Indicates when changes were last made to the data basis for the verb</td>
    <td>1</td>
</tr>
<tr>
    <td><a name="tilhoerer-laereplan"></a>tilhoerer-laereplan</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Reference object</a></td>
    <td>Reference to object of type [[laereplan_lk20|eng_type_laereplan_lk20]] to indicate which curriculum the verb description applies to where the property "<a href="#globalt-verb">globalt-verb</a>" is set to "false". If "true", "tilhoerer-laereplan" gets the value "null".</td>
    <td>0..1</td>
</tr>
<tr>
    <td>rekkefoelge</td>
    <td>Int</td>
    <td>Indicates position in the order when listed together with other verbs. Verbs with the value "true" on the property "<a href="#globalt-verb">globalt-verb</a>" form a list ordered from (currently) 1 to 18, while verbs where globalt-verb is set to "false" get their own curriculum-specific order series for the verbs within the curriculum.</td>
    <td>1</td>
</tr>
</table>