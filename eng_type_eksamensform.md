> - This page is part of
>    - [[More in depth|engMer-i-dybden]]
>    - [[List of all types / classes in Grep|engListe-over-alle-typene-i-Grep]]
> - Norwegian version: [[eksamensform|type_eksamensform]]
> - See also glossary lookup on [[eksamensform]]<sup>@nob</sup>

<a name="eksamensform"></a>
# 1. eksamensform | examination-form<sup>@eng</sup>
###### Description
way in which an examination or a trade or journeyman test is taken

**Note:** Instances in Grep: no examination (ingen eksamen), written, oral, practical, oral-practical, written-oral, trade test (fagprøve) and journeyman test (svenneprøve); "ingen eksamen" is used when the subject has no examination. The regulation (opplæringsforskrifta § 9-28 first paragraph) mentions written, oral, practical and combinations of these. Udir's guidelines for upper secondary diplomas (chapter 6.1) only allow S, M, MP and P on the diploma, and indicate a trade or journeyman test with a subject note (FAM27, FAM28).

Instances of this grep-type: see the <a href="https://data.udir.no/kl06/v201906/eksamensformer">json array</a>.

###### Example
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/eksamensformer/eksamensform_6
```
The response (abbreviated, "…" marks omitted content):
```json
{
  "kode": "eksamensform_6",
  "uri": "http://psi.udir.no/kl06/eksamensform_6",
  "url-data": "https://data.udir.no/kl06/v201906/eksamensformer/eksamensform_6",
  "tittel": [
    {
      "spraak": "default",
      "verdi": "Fagprøve"
    },
    "…"
  ],
  "grep-type": "http://psi.udir.no/ontologi/kl06/eksamensform",
  "status": "https://data.udir.no/kl06/v201906/status/status_publisert",
  …
}
```

###### In SPARQL
The grep-type is `u:eksamensform` (`http://psi.udir.no/ontologi/kl06/eksamensform`). The first ten instances:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?kode ?tittel WHERE {
  ?x a u:eksamensform ;
     u:kode ?kode .
  OPTIONAL { ?x u:tittel ?tittel FILTER(lang(?tittel) = "default") }
} ORDER BY ?kode LIMIT 10
```
See [Grep's SPARQL service](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste) (in Norwegian) for how to run the query.

###### Properties, eksamensform

<table>
<tr><th>Property</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>

<tr><td>id</td>
    <td>UUID</td>
    <td>Globally unique identifier for the examination form</td>
    <td>1</td>
</tr>
<tr><td>kode</td>
    <td>String</td>
    <td>Locally unique identifier for the examination form</td>
    <td>1</td>
</tr>
<tr><td>uri</td>
    <td>URI</td>
    <td>Unique URL-based identifier for the examination form</td>
    <td>1</td>
</tr>
<tr><td>url-data</td>
    <td>URI</td>
    <td>Unique URL-based link to detailed information about the examination form</td>
    <td>1</td>
</tr>
<tr><td>tittel</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>The examination form's title</td>
    <td>1..*</td>
</tr>
<tr><td>kortform</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>Short form of title</td>
    <td>0..*</td>
</tr>
<tr><td>grep-type</td>
    <td>URI</td>
    <td>Specifies the type to be "examination form"</td>
    <td>1</td>
</tr>
<tr><td>sist-endret</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Timestamp</a></td>
    <td>Indicates when changes were last made to the data basis for the examination form</td>
    <td>1</td>
</tr>
<tr>
    <td>gyldig-fra</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Timestamp</a></td>
    <td>Property for the examination form to indicate from which date it is valid</td>
    <td>0..1</td>
</tr>
<tr>
    <td>gyldig-til</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Timestamp</a></td>
    <td>Property for the examination form to indicate the last date it is valid</td>
    <td>0..1</td>
</tr>
<tr>
    <td>status</td>
    <td>URI</td>
    <td>Indicates whether the examination form is "publisert" (published) or "utgått" (expired)</td>
    <td>1</td>
</tr>
<tr>
    <td>rekkefoelge</td>
    <td>Int</td>
    <td>Indicates position in the order when the element is listed together with others of the same type</td>
    <td>1</td>
</tr>
</table>