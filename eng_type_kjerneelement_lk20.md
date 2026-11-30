> - This page is part of
>    - [[More in depth|engMer-i-dybden]]
>    - [[List of all types / classes in Grep|engListe-over-alle-typene-i-Grep]]
> - See also glossary lookup on [[kjerneelement]] (core element<sup>@eng</sup>)

<!-- <br>&#128679; &#128679; &#128679; Denne siden er ikke ferdig...  &#128679; &#128679; &#128679;
-->

<a name="kjerneelement_lk20"></a>
# 1. kjerneelement_lk20 (core_element_lk20<sup>@eng</sup>)
###### Description 
part of a curriculum that, together with the others in the same curriculum, expresses what is most important in the subject and what pupils, apprentices and practice candidates must learn to master and use the subject

**Note:** Core elements can be areas of knowledge, methods, concepts, ways of thinking and forms of expression. The concept exists only in LK20.

Instances of this grep-type: see the <a href="https://data.udir.no/kl06/v201906/kjerneelementer-lk20">json array</a>.

###### Example
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/kjerneelementer-lk20/KE259
```
The response (abbreviated, "…" marks omitted content):
```json
{
  "kode": "KE259",
  "uri": "http://psi.udir.no/kl06/KE259",
  "url-data": "https://data.udir.no/kl06/v201906/kjerneelementer-lk20/KE259",
  "tittel": {
    "tekst": [
      {
        "spraak": "default",
        "verdi": "Grunntrening"
      },
      "…"
    ],
    "forskrift": true
  },
  "beskrivelse": {
    "tekst": [
      {
        "spraak": "default",
        "verdi": "<p>Kjerneelementet grunntrening handler om å utforske egne bevegelsesmuligheter i ulike treningsformer. Grunnt…"
      },
      "…"
    ],
    "forskrift": true
  },
  "grep-type": "http://psi.udir.no/ontologi/kl06/kjerneelement_lk20",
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
The grep-type is `u:kjerneelement_lk20` (`http://psi.udir.no/ontologi/kl06/kjerneelement_lk20`). The first ten instances:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?kode ?tittel WHERE {
  ?x a u:kjerneelement_lk20 ;
     u:kode ?kode .
  OPTIONAL { ?x u:tittel ?tittel FILTER(lang(?tittel) = "default") }
} ORDER BY ?kode LIMIT 10
```
See [Grep's SPARQL service](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste) (in Norwegian) for how to run the query.

###### Properties, kjerneelement_lk20

<table>
<tr><th>Property</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>
<tr>
    <td>rekkefoelge (order<sup>@eng</sup>)</td>
    <td>Int</td>
    <td>Property that indicates where in the series of other core elements in the same curriculum this is to be listed</td>
    <td>1</td>
</tr>
<tr>
    <td>uri</td>
    <td>URI</td>
    <td>Globally unique URL-based identifier for the core element</td>
    <td>1</td>
</tr>
<tr>
    <td>id</td>
    <td>UUID</td>
    <td>Globally unique identifier for the core element</td>
    <td>1</td>
</tr>
<tr>
    <td>kode (code<sup>@eng</sup>)</td>
    <td>String</td>
    <td>Locally unique identifier for the core element</td>
    <td>1</td>
</tr>
<tr>
    <td>url-data</td>
    <td>URI</td>
    <td>Unique URL-based link to detailed information about the core element</td>
    <td>1</td>
</tr>
<tr>
    <td>tittel (title<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">Regulatory text (Forskriftstekst)</a></td>
    <td>Title of the core element</td><td>1</td></tr>
<tr>

    <td>beskrivelse (description<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">Regulatory text (Forskriftstekst)</a></td>
    <td>The description of the core element</td><td>1</td></tr>
<tr>
    <td>grep-type</td>
    <td>URI</td>
    <td>Specifies the type to be "kjerneelement_lk20"</td>
    <td>1</td>
</tr>
<tr>
    <td>forklaring (explanation<sup>@eng</sup>)</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>Pedagogical text for the core element that is not part of the regulation, but written by the curriculum authors or those who manage the curriculum</td>
    <td>0..*</td></tr>
<tr>
    <td>status</td>
    <td>URI</td>
    <td>Indicates whether the core element is "publisert" (published<sup>@eng</sup>) or "utgått" ("expired"<sup>@eng</sup>)</td>
    <td>1</td>
</tr>
<tr>
    <td>sist-endret (last-modified<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Timestamp</a><sup>@nob</sup></td>
    <td>Indicates when changes were last made to the data basis for the core element</td>
    <td>1</td>
</tr>
<tr>
    <td>tilhoerer-laereplan (belongs to the curriculum<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Reference object</a></td>
    <td>Reference to object (of type [[laereplan_lk20|eng_type_laereplan_lk20]] (curriculum_lk20)) to indicate which curriculum the core element belongs to</td>
    <td>1</td>
</tr>
</table>