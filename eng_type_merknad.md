> - This page is part of
>    - [[More in depth|engMer-i-dybden]]
>    - [[List of all types / classes in Grep|engListe-over-alle-typene-i-Grep]]
> - Norwegian version: [[merknad|type_merknad]]
> - See also glossary lookup on [[merknad]]<sup>@nob</sup>
<!-- 
-->
<!-- <br>&#128679; &#128679; &#128679; This page is not finished...  &#128679; &#128679; &#128679;
-->

<a name="merknad"></a>
# 1. merknad | note<sup>@eng</sup>
###### Description
note issued by the Norwegian Directorate for Education and Training that is entered on a diploma or certificate of competence, either as a subject note about one subject or as a diploma note about the education or the whole document <a href="https://data.udir.no/kl06/v201906/merknader">notes (merknader)</a>.

**Note:** Source: Udir's guidelines for completing diplomas and certificates of competence for upper secondary education 2026, chapter 3. Subject note (fagmerknad): gives information about the subject that does not appear from grades or examination form, elaborates on grades or examination form, or refers to an attachment. Diploma note (vitnemålsmerknad): gives information about the education in general or the whole diploma/certificate of competence, refers to an attachment, or elaborates on a subject note. There is room for one subject note per subject.

Instances of this grep-type: see the <a href="https://data.udir.no/kl06/v201906/merknader">json array</a>.

###### Example
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/merknader/FAM42
```
The response (abbreviated, "…" marks omitted content):
```json
{
  "kode": "FAM42",
  "uri": "http://psi.udir.no/kl06/FAM42",
  "url-data": "https://data.udir.no/kl06/v201906/merknader/FAM42",
  "tittel": [
    {
      "spraak": "default",
      "verdi": "Gjelder <programområdekode>"
    },
    "…"
  ],
  "grep-type": "http://psi.udir.no/ontologi/kl06/merknad",
  "status": "https://data.udir.no/kl06/v201906/status/status_publisert",
  "opplaeringsnivaa": [
    {
      "kode": "opplaeringsnivaa_videregaaende",
      "url-data": "https://data.udir.no/kl06/v201906/opplaeringsnivaa/opplaeringsnivaa_videregaaende",
      "tittel": "Videregående opplæring"
    }
  ],
  "kortform": [
    {
      "spraak": "default",
      "verdi": "Gjelder <programområdekode>"
    },
    "…"
  ],
  "merknads-type": {
    "url-data": "https://data.udir.no/kl06/v201906/merknadstype/merknadstype_fagmerknad"
  },
  "dokumenttype": [
    {
      "url-data": "https://data.udir.no/kl06/v201906/dokumenttype/dokumenttype_kompetansebevis"
    },
    "… 2 in total"
  ],
  …
}
```

###### In SPARQL
The grep-type is `u:merknad` (`http://psi.udir.no/ontologi/kl06/merknad`). The first ten instances:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?kode ?tittel WHERE {
  ?x a u:merknad ;
     u:kode ?kode .
  OPTIONAL { ?x u:tittel ?tittel FILTER(lang(?tittel) = "default") }
} ORDER BY ?kode LIMIT 10
```
See [Grep's SPARQL service](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste) (in Norwegian) for how to run the query.

###### Properties, merknad

<table>
<tr>
    <th>Property</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>
<tr><td>id</td>
    <td>UUID</td>
    <td>Globally unique identifier for the note</td>
    <td>1</td>
</tr>
<tr><td>kode</td>
    <td>String</td>
    <td>Locally unique identifier for the note</td>
    <td>1</td>
</tr>
<tr>
    <td>url-data</td>
    <td>URI</td>
    <td>Unique URL-based link to detailed information about the note</td>
    <td>1</td>
</tr>
<tr>
    <td>tittel</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>The note's title</td>
    <td>1..*</td>
</tr>
<tr>
    <td>uri</td>
    <td>URI</td>
    <td>Globally unique URL-based identifier for the note</td>
    <td>1</td>
</tr>
<tr>
    <td>grep-type</td>
    <td>URI</td>
    <td>Specifies the type to be "note"</td>
    <td>1</td>
</tr>
<tr>
    <td>status</td>
    <td>URI</td>
    <td>Indicates whether the note is "publisert" (published) or "utgått" (expired)</td>
    <td>1</td>
</tr>
<tr>
    <td>tidligere-navn</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Reference(s) to object(s) (of type [[tidligere-navn|eng_type_tidligere_navn]]) to indicate a previous version of "tittel" (title)<br><b>Note:</b> This field does not exist in REST or RDF today. Previous names of notes are found from the other side, via the type [[tidligere_navn|eng_type_tidligere_navn]] and the property <code>tidligere-navn-for</code>.</td>
    <td>0..*</td>
</tr>
<tr>
    <td>sist-endret</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Timestamp</a></td>
    <td>Indicates when changes were last made to the data basis for the note</td>
    <td>1</td>
</tr>
<tr>
<td>relaterte-aarstrinn</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Reference(s) to objects (of type [[aarstrinn|eng_type_aarstrinn]]) indicating which year levels it is relevant for</td>
    <td>0..*</td>
</tr>
<tr>
<td>opplaeringsnivaa</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Reference(s) to objects (of type [[opplaeringsnivaa|eng_type_opplaeringsnivaa]]) indicating which teaching levels it is relevant for</td>
    <td>1..*</td>
</tr>
<tr>
    <td>kortform</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>Short form of title</td>
    <td>0..*</td>
</tr>
<tr>
    <td>merknads-type</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Reference object</a></td>
    <td>Reference to object (of type [[merknadstype|eng_type_merknadstype]]) to indicate whether it is a "Fagmerknad" (subject note) or a "Vitnemålsmerknad" (diploma note)<br> Note: the name contains a hyphen (merknads-type), which it strictly speaking should not. This is an oversight that we are not changing now.</td>
    <td>1</td>
</tr>
<tr>
    <td><a href="#dokumenttype">dokumenttype</a></td>
    <td>Array of objects</td>
    <td>Reference(s) to object(s) (of type [[dokumenttype|eng_type_dokumenttype]]) to indicate whether the note applies to the document type "Kompetansebevis" (certificate of competence), "Vitnemål" (diploma) or both</td>
    <td>0..*</td>
</tr>
<tr>
<td>relaterte-fag</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Reference(s) to objects (of type [[fagkode|eng_type_fagkode]]) indicating which subject codes this note applies to</td>
    <td>0..*</td>
</tr>
<tr>
    <td>krav-om-vedlegg</td>
    <td>Boolean</td>
    <td>Property for note (subject and diploma notes) to indicate whether there is a requirement for an attachment to the diploma linked to the information in the note</td>
    <td>1</td>
</tr>
<tr>
    <td>merknad-bruksomraade</td>
    <td>String</td>
    <td>Property for subject note to describe when it is to be used. The value is <code>null</code> for notes without a description of the area of use</td>
    <td>0..1</td>
</tr>
<tr><td><a href="#gyldighetsperiode">gyldighetsperiode</a></td>
    <td>Object</td>
    <td>Property for note to indicate when it is valid</td>
    <td>1</td>
</tr>
</table>

<a name="dokumenttype"></a>
## 1.1 dokumenttype
###### Description
Property for note to indicate whether the note applies to either "Kompetansebevis" (certificate of competence) or "Vitnemål" (diploma).

###### Properties, dokumenttype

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
    <td>The name of the document type, e.g. "Kompetansebevis" or "Vitnemål"</td>
    <td>1..*</td>
</tr>
<tr>
    <td>uri</td>
    <td>URI</td>
    <td>Globally unique URL-based identifier for the document type</td>
    <td>1</td>
</tr>
<tr>
    <td>url-data</td>
    <td>URI</td>
    <td>Unique URL-based link to detailed information about the document type</td>
    <td>1</td>
</tr>
<tr>
    <td>grep-type</td>
    <td>URI</td>
    <td>Specifies the type to be "document type"</td>
    <td>1</td>
</tr>
</table>

<a name="gyldighetsperiode"></a>
## 1.2. gyldighetsperiode
###### Description
Property for note to indicate when it is valid.

###### Properties, gyldighetsperiode
<table>
<tr>
    <th>Property</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>
<tr>
    <td><a href="#gyldig-fra">gyldig-fra</a></td>
    <td>Object</td>
    <td>From when the note is valid</td>
    <td>1</td>
</tr>
<tr>
    <td><a href="#gyldig-til">gyldig-til</a></td>
    <td>Object</td>
    <td>Until when the note is valid</td>
    <td>1</td>
</tr>
</table>

<a name="gyldig-fra"></a>
### 1.2.1. gyldig-fra
###### Description
From when the note is valid.

###### Properties, gyldig-fra
<table>
<tr>
    <th>Property</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>
<tr>
    <td>overskrift</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>The heading "Valid from <>" in several languages</td>
    <td>1..*</td>
</tr>
<tr>
    <td>dato</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#tidsstempel">tidsstempel</a></td>
    <td>The date the note is valid from. The value is <code>null</code> when no from date is given</td>
    <td>0..1</td>
</tr>
</table>


<a name="gyldig-til"></a>
### 1.2.2. gyldig-til
###### Description
Until when the note is valid.

###### Properties, gyldig-til
<table>
<tr>
    <th>Property</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>
<tr>
    <td>overskrift</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>The heading "Valid until <>" in several languages</td>
    <td>1..*</td>
</tr>
<tr>
    <td>dato</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#tidsstempel">tidsstempel</a></td>
    <td>The date the note is valid until. The value is <code>null</code> when no until date is given</td>
    <td>0..1</td>
</tr>
</table>