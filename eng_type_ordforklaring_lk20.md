> - This page is part of
>    - [[More in depth|engMer-i-dybden]]
>    - [[List of all types / classes in Grep|engListe-over-alle-typene-i-Grep]]
> - Norwegian version: [[ordforklaring_lk20|type_ordforklaring_lk20]]

<a name="ordforklaring_lk20"></a>
# 1. ordforklaring_lk20 | word-explanation<sup>@eng</sup>
###### Description
educational text written by the curriculum authors or those who manage the curriculum, to explain a word or phrase in the curriculum<br>
Note that this is a new type introduced with the Knowledge Promotion LK20 (the curriculum renewal, <i>fagfornyelsen</i>).

**Note:** The explanations are not part of the regulation text. The type was introduced with LK20.

Instances of this grep-type: <a href="https://data.udir.no/kl06/v201906/ordforklaringer-lk20">https://data.udir.no/kl06/v201906/ordforklaringer-lk20</a>.

###### Example
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/ordforklaringer-lk20/OF9
```
The response (abbreviated, "…" marks omitted content):
```json
{
  "kode": "OF9",
  "uri": "http://psi.udir.no/kl06/OF9",
  "url-data": "https://data.udir.no/kl06/v201906/ordforklaringer-lk20/OF9",
  "tittel": [
    {
      "spraak": "default",
      "verdi": "Kroppslig læring"
    },
    "…"
  ],
  "beskrivelse": [
    {
      "spraak": "default",
      "verdi": "<p>Kroppslig læring betyr at læringen skjer i hele kroppen, i hele mennesket og mellom mennesker sosialt og ro…"
    },
    "…"
  ],
  "grep-type": "http://psi.udir.no/ontologi/kl06/ordforklaring_lk20",
  "status": "https://data.udir.no/kl06/v201906/status/status_publisert",
  "tilhoerer-laereplan": {
    "kode": "MDD02-02",
    "url-data": "https://data.udir.no/kl06/v201906/laereplaner-lk20/MDD02-02",
    "tittel": "Læreplan i bevegelse"
  },
  …
}
```

###### In SPARQL
The grep-type is `u:ordforklaring_lk20` (`http://psi.udir.no/ontologi/kl06/ordforklaring_lk20`). The first ten instances:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?kode ?tittel WHERE {
  ?x a u:ordforklaring_lk20 ;
     u:kode ?kode .
  OPTIONAL { ?x u:tittel ?tittel FILTER(lang(?tittel) = "default") }
} ORDER BY ?kode LIMIT 10
```
See [Grep's SPARQL service](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste) (in Norwegian) for how to run the query.

###### Properties, ordforklaring_lk20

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
    <td>The explanation text, language versioned</td>
    <td>1..*</td>
</tr>
<tr>
    <td>id</td>
    <td>UUID</td>
    <td>Globally unique identifier for the word explanation</td>
    <td>1</td>
</tr>
<tr>
    <td>kode</td>
    <td>String</td>
    <td>Locally unique identifier for the word explanation</td>
    <td>1</td>
</tr>
<tr>
    <td>uri</td>
    <td>URI</td>
    <td>Globally unique URL-based identifier for the word explanation</td>
    <td>1</td>
</tr>
<tr>
    <td>url-data</td>
    <td>URI</td>
    <td>Unique URL-based link to detailed information about the word explanation</td>
    <td>1</td>
</tr>
<tr>
    <td>tittel</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>The word or phrase explained in 'beskrivelse', language versioned</td>
    <td>1..*</td>
</tr>
<tr>
    <td>grep-type</td>
    <td>URI</td>
    <td>Specifies the type to be "ordforklaring_lk20"</td>
    <td>1</td>
</tr>
<tr>
    <td>status</td>
    <td>URI</td>
    <td>Indicates whether the word explanation is "publisert" (published) or "utgått" (expired)</td>
    <td>1</td>
</tr>
<tr>
    <td>sist-endret</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Timestamp</a></td>
    <td>Indicates when changes were last made to the data basis for the word explanation</td>
    <td>1</td>
</tr>
<tr>
    <td>tilhoerer-laereplan</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Reference object</a></td>
    <td>Reference to an object (of type [[laereplan_lk20|eng_type_laereplan_lk20]]) indicating which curriculum the word explanation is used in</td>
    <td>1</td>
</tr>
<tr>
    <td>rekkefoelge</td>
    <td>Int</td>
    <td>Indicates position in the order when the word explanations of a curriculum are listed</td>
    <td>1</td>
</tr>
</table>
