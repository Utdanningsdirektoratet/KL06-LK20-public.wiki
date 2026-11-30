> - This page is part of
>    - [[More in depth|engMer-i-dybden]]
>    - [[List of all types / classes in Grep|engListe-over-alle-typene-i-Grep]]
> - Norwegian version: [[dokumenttype|type_dokumenttype]]
> - See also glossary lookup on [[dokumenttype]]<sup>@nob</sup>

<a name="dokumenttype"></a>
# 1. dokumenttype | document-type<sup>@eng</sup>
###### Description
document that documents completed education: diploma or certificate of competence

**Note:** Source: Udir's guidelines for completing diplomas and certificates of competence for upper secondary education (2026), chapter 1. Diploma (vitnemål): "documentation of a completed and passed upper secondary education programme that provides general university admissions certification and/or vocational competence" (translated). Certificate of competence (kompetansebevis): "documentation of completed upper secondary education that does not qualify for a diploma or a trade or journeyman certificate" (translated).

Instances of this grep-type: see the <a href="https://data.udir.no/kl06/v201906/dokumenttype">json array</a>.

###### Example
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/dokumenttype/dokumenttype_kompetansebevis
```
The response (abbreviated, "…" marks omitted content):
```json
{
  "kode": "dokumenttype_kompetansebevis",
  "uri": "http://psi.udir.no/kl06/dokumenttype_kompetansebevis",
  "url-data": "https://data.udir.no/kl06/v201906/dokumenttype/dokumenttype_kompetansebevis",
  "beskrivelse": [
    {
      "spraak": "default",
      "verdi": "Kompetansebevis"
    },
    "…"
  ],
  "grep-type": "http://psi.udir.no/ontologi/kl06/dokumenttype",
  "status": "https://data.udir.no/kl06/v201906/status/status_publisert",
  …
}
```

###### In SPARQL
The grep-type is `u:dokumenttype` (`http://psi.udir.no/ontologi/kl06/dokumenttype`). The first ten instances:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?kode ?beskrivelse WHERE {
  ?x a u:dokumenttype ;
     u:kode ?kode .
  OPTIONAL { ?x u:beskrivelse ?beskrivelse FILTER(lang(?beskrivelse) = "default") }
} ORDER BY ?kode LIMIT 10
```
See [Grep's SPARQL service](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste) (in Norwegian) for how to run the query.

###### Properties, dokumenttype

<table>
<tr><th>Property</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>

<tr><td>id</td>
    <td>UUID</td>
    <td>Globally unique identifier for the document type</td>
    <td>1</td>
</tr>
<tr><td>kode</td>
    <td>String</td>
    <td>Locally unique identifier for the document type</td>
    <td>1</td>
</tr>
<tr><td>uri</td>
    <td>URI</td>
    <td>Unique URL-based identifier for the document type</td>
    <td>1</td>
</tr>
<tr><td>url-data</td>
    <td>URI</td>
    <td>Unique URL-based link to detailed information about the document type</td>
    <td>1</td>
</tr>
<tr><td>beskrivelse</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>The document type's title</td>
    <td>1..*</td>
</tr>
<tr><td>kortform</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>Short form of the document type (currently not in use)</td>
    <td>0..*</td>
</tr>
<tr><td>grep-type</td>
    <td>URI</td>
    <td>Specifies the type to be "document type"</td>
    <td>1</td>
</tr>
<tr><td>status</td>
    <td>URI</td>
    <td>Indicates whether the document type is "publisert" (published) or "utgått" (expired)</td>
    <td>1</td>
</tr>
<tr><td>sist-endret</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Timestamp</a></td>
    <td>Indicates when changes were last made to the data basis for the document type</td>
    <td>1</td>
</tr>
<tr><td>gyldig-fra</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Timestamp</a></td><td>Property for the document type to indicate from which date it is valid</td><td>0..1</td></tr>

<tr><td>gyldig-til</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Timestamp</a></td><td>Property for the document type to indicate the last date it is valid</td><td>0..1</td></tr>

<tr>
    <td>rekkefoelge</td>
    <td>Int</td>
    <td>Indicates position in the order when the element is listed together with others of the same type</td>
    <td>1</td>
</tr>
</table>