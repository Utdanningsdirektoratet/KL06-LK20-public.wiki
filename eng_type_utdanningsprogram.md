> - This page is part of
>    - [[More in depth|engMer-i-dybden]]
>    - [[List of all types / classes in Grep|engListe-over-alle-typene-i-Grep]]
> - Norwegian version: [[utdanningsprogram|type_utdanningsprogram]]
> - See also glossary lookup on [[utdanningsprogram]]<sup>@nob</sup>

<!-- <br>&#128679; &#128679; &#128679; This page is not finished...  &#128679; &#128679; &#128679;
-->

<a name="utdanningsprogram"></a>
# 1. utdanningsprogram | education-programme<sup>@eng</sup>
###### Description
educational pathway in upper secondary education leading to qualification for higher education, vocational competence, or a trade or journeyman certificate

**Note:** Source: Circular Udir-1 for a given year.

Instances of this grep-type: see the <a href="https://data.udir.no/kl06/v201906/utdanningsprogram">json array</a>.

###### Example
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/utdanningsprogram/BA
```
The response (abbreviated, "…" marks omitted content):
```json
{
  "kode": "BA",
  "uri": "http://psi.udir.no/kl06/BA",
  "url-data": "https://data.udir.no/kl06/v201906/utdanningsprogram/BA",
  "tittel": [
    {
      "spraak": "default",
      "verdi": "Bygg- og anleggsteknikk"
    },
    "…"
  ],
  "grep-type": "http://psi.udir.no/ontologi/kl06/utdanningsprogram",
  "status": "https://data.udir.no/kl06/v201906/status/status_publisert",
  "kortform": [
    {
      "spraak": "default",
      "verdi": "Bygg- og anleggsteknikk"
    },
    "…"
  ],
  "type-utdanningsprogram": {
    "url-data": "https://data.udir.no/kl06/v201906/utdanningsprogramtype/utdanningsprogramtype_yrkesfaglig"
  },
  "foerste-semester": {
    "url-data": "https://data.udir.no/kl06/v201906/semester/semester_hoest_2006"
  },
  …
}
```

###### In SPARQL
The grep-type is `u:utdanningsprogram` (`http://psi.udir.no/ontologi/kl06/utdanningsprogram`). The first ten instances:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?kode ?tittel WHERE {
  ?x a u:utdanningsprogram ;
     u:kode ?kode .
  OPTIONAL { ?x u:tittel ?tittel FILTER(lang(?tittel) = "default") }
} ORDER BY ?kode LIMIT 10
```
See [Grep's SPARQL service](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste) (in Norwegian) for how to run the query.

###### Properties, utdanningsprogram

<table>
<tr><th>Property</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>
<tr>
    <td>id</td>
    <td>URI</td>
    <td>Globally unique identifier for the education programme</td>
    <td>1</td>
</tr>
<tr>
    <td>kode</td>
    <td>String</td>
    <td>Locally unique identifier for the education programme</td>
    <td>1</td>
</tr>
<tr>
    <td>uri</td>
    <td>URI</td>
    <td>Globally unique URL-based identifier for the education programme</td>
    <td>1</td>
</tr>
<tr>
    <td>url-data</td>
    <td>URI</td>
    <td>Unique URL-based link to detailed information about the education programme</td>
    <td>1</td>
</tr>
<tr>
    <td>tittel</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>The education programme's title</td>
    <td>1..*</td>
</tr>
<tr>
    <td>grep-type</td>
    <td>URI</td>
    <td>Specifies the type to be "education programme"</td>
    <td>1</td>
</tr>
<tr>
    <td>status</td>
    <td>URI</td>
    <td>Indicates whether the education programme is "publisert" (published) or "utgått" (expired)</td>
    <td>1</td>
</tr>
<tr>
    <td>tidligere-navn</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Reference(s) to object(s) (of type [[tidligere-navn|eng_type_tidligere_navn]]) to indicate a previous version of "tittel" (title)</td>
    <td>0..*</td>
</tr>
<tr>
    <td>sist-endret</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Timestamp</a></td>
    <td>Indicates when changes were last made to the data basis for the education programme</td>
    <td>1</td>
</tr>
<tr>
    <td>kortform</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>Short form of the title of the education programme</td>
    <td>1..*</td>
</tr>
<tr>
    <td>type-utdanningsprogram</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#251-referansevariant-uten-egentlig-type">Referanseobjekt</a></td>
    <td>Property for education programme to indicate whether the education programme is either a "Studieforberedende utdanningsprogram" (programme for general studies) or a "Yrkesfaglig utdanningsprogram" (vocational education programme).<br> See <a href="https://sparql-data.udir.no/repositories/201906?query=PREFIX%20u%3A%20%3Chttp%3A%2F%2Fpsi.udir.no%2Fontologi%2Fkl06%2F%3E%0APREFIX%20d%3A%20%3Chttp%3A%2F%2Fpsi.udir.no%2Fkl06%2F%3E%0Aselect%20distinct%20%3Fo%20where%20%7B%20%0A%20%20%20%20%3Fs%20u%3Atype-utdanningsprogram%20%3Fo%0A%7D">SPARQL query with available URI values</a></td>
    <td>1</td>
</tr>
<tr>
    <td>tilleggsopplysninger</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>Property for education programme to indicate additional administrative information</td>
    <td>0..*</td>
</tr>
<tr>
    <td>erstatter</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Reference(s) to object(s) (of type [[utdanningsprogram|eng_type_utdanningsprogram]]) to indicate which education programme(s) this replaces</td>
    <td>0..*</td>
</tr>
<tr>
    <td>erstattes-av</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Reference(s) to object(s) (of type [[utdanningsprogram|eng_type_utdanningsprogram]]) to indicate which education programme(s) this is replaced by</td>
    <td>0..*</td>
</tr>
<tr>
    <td><a href="foerste-semester">foerste-semester</a></td>
    <td>Object</a></td>
    <td>Reference to object (of type [[semester|eng_type_semester]]) to indicate from when the education programme is valid</td>
    <td>1</td>
</tr>
<tr>
    <td><a href="siste-semester">siste-semester</a></td>
    <td>Object</a></td>
    <td>Reference to object (of type [[semester|eng_type_semester]]) to indicate until when the education programme is valid</td>
    <td>0..1</td>
</tr>
</table>