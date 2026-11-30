> - This page is part of
>    - [[More in depth|engMer-i-dybden]]
>    - [[List of all types / classes in Grep|engListe-over-alle-typene-i-Grep]]
> - Norwegian version: [[programomraade|type_programomraade]]
> - See also glossary lookup on [[programområde]]<sup>@nob</sup>

<!-- <br>&#128679; &#128679; &#128679; This page is not finished...  &#128679; &#128679; &#128679;
-->

<a name="programomraade"></a>
# 1. programomraade | programme-area<sup>@eng</sup>
###### Description
adopted package of subjects with a given total number of annual hours, taken under an education programme

Instances of this grep-type: see the <a href="https://data.udir.no/kl06/v201906/programomraader">json array</a>.

###### Example
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/programomraader/BABAN3----
```
The response (abbreviated, "…" marks omitted content):
```json
{
  "kode": "BABAN3----",
  "uri": "http://psi.udir.no/kl06/BABAN3----",
  "url-data": "https://data.udir.no/kl06/v201906/programomraader/BABAN3----",
  "tittel": [
    {
      "spraak": "default",
      "verdi": "Banemontørfaget"
    },
    "…"
  ],
  "grep-type": "http://psi.udir.no/ontologi/kl06/programomraade",
  "status": "https://data.udir.no/kl06/v201906/status/status_publisert",
  "utdanningsprogram-referanse": [
    {
      "kode": "BA",
      "url-data": "https://data.udir.no/kl06/v201906/utdanningsprogram/BA",
      "tittel": "Bygg- og anleggsteknikk"
    }
  ],
  "kortform": [
    {
      "spraak": "default",
      "verdi": "Banemontørfaget"
    },
    "…"
  ],
  "landslinje": false,
  "landsdekkende-linje": false,
  …
}
```

###### In SPARQL
The grep-type is `u:programomraade` (`http://psi.udir.no/ontologi/kl06/programomraade`). The first ten instances:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?kode ?tittel WHERE {
  ?x a u:programomraade ;
     u:kode ?kode .
  OPTIONAL { ?x u:tittel ?tittel FILTER(lang(?tittel) = "default") }
} ORDER BY ?kode LIMIT 10
```
See [Grep's SPARQL service](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste) (in Norwegian) for how to run the query.

###### Properties, programomraade

<table>
<tr><th>Property</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>
<tr>
    <td>id</td>
    <td>UUID</td>
    <td>Globally unique identifier for the programme area</td>
    <td>1</td>
</tr>
<tr>
    <td>kode</td>
    <td>String</td>
    <td>Locally unique identifier for the programme area</td>
    <td>1</td>
</tr>
<tr>
    <td>uri</td>
    <td>URI</td>
    <td>Globally unique URL-based identifier for the programme area</td>
    <td>1</td>
</tr>
<tr>
    <td>url-data</td>
    <td>URI</td>
    <td>Unique URL-based link to detailed information about the programme area</td>
    <td>1</td>
</tr>
<tr>
    <td>tittel</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>The programme area's title</td>
    <td>1..*</td>
</tr>
<tr>
    <td>grep-type</td>
    <td>URI</td>
    <td>Specifies the type to be "programme area"</td>
    <td>1</td>
</tr>
<tr>
    <td>status</td>
    <td>URI</td>
    <td>Indicates whether the programme area is "publisert" (published) or "utgått" (expired)</td>
    <td>1</td>
</tr>
<tr>
    <td>tidligere-navn</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Reference(s) to object(s) (of type [[tidligere-navn|eng_type_tidligere_navn]]) to indicate a previous version of "tittel" (title)<br><b>Note:</b> This field does not exist in REST or RDF today. Previous names of programme areas are found from the other side, via the type [[tidligere_navn|eng_type_tidligere_navn]] and the property <code>tidligere-navn-for</code>.</td>
    <td>0..*</td>
</tr>
<tr>
    <td>sist-endret</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Timestamp</a></td>
    <td>Indicates when changes were last made to the data basis for the programme area</td>
    <td>1</td>
</tr>
<tr>
    <td>merkelapper</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Reference(s) to object(s) (of type [[merkelapp|eng_type_merkelapp]]) to indicate specific characteristics of the programme area</td>
    <td>0..*</td>
</tr>
<tr>
    <td>utdanningsprogram-referanse</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Reference(s) to object(s) (of type [[merkelapp|eng_type_merkelapp]]) to indicate specific characteristics of the programme area</td>
    <td>0..*</td>
</tr>
<tr>
    <td>kortform</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>Short form of the title of the programme area</td>
    <td>0..*</td>
</tr>
<tr>
    <td>landslinje</td>
    <td>Boolean</td>
    <td>Property for programme area to indicate that it is an offering for pupils from the whole country, partly funded by the state</td>
    <td>1</td>
</tr>
<tr>
    <td>landsdekkende-linje</td>
    <td>Boolean</td>
    <td>Property for programme area to indicate whether the programme area represents a nationwide line/offering, funded by the county</td>
    <td>1</td>
</tr>
<tr>
    <td>programomraade-type</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#251-referansevariant-uten-egentlig-type">Referanseobjekt</a></td>
    <td>Property for programme area to indicate whether the training takes place in school or in a company, or whether it is taken as a special pathway.<br> See <a href="https://sparql-data.udir.no/repositories/201906?query=PREFIX%20u%3A%20%3Chttp%3A%2F%2Fpsi.udir.no%2Fontologi%2Fkl06%2F%3E%0APREFIX%20d%3A%20%3Chttp%3A%2F%2Fpsi.udir.no%2Fkl06%2F%3E%0Aselect%20distinct%20%3Fo%20where%20%7B%20%0A%20%20%20%20%3Fs%20u%3Aprogramomraade-type%20%3Fo%0A%7D">SPARQL query with available URI values</a></td>
    <td>1</td>
</tr>
<tr>
    <td>aarstimer</td>
    <td>Int</td>
    <td>Property for programme area to indicate how many hours (60-minute units) are allocated for one school year</td>
    <td>0..1</td>
</tr>
<tr>
    <td>aarstimer-samisk</td>
    <td>Int</td>
    <td>Property for programme area to indicate how many hours (60-minute units) are allocated for one school year for pupils who follow the Knowledge Promotion Sami</td>
    <td>0..1</td>
</tr>
<tr>
    <td>aarstimer-doeve-og-tunghoerte</td>
    <td>Int</td>
    <td>Property for programme area to indicate how many hours (60-minute units) are allocated for one school year for the deaf and hard of hearing</td>
    <td>0..1</td>
</tr>
<tr>
    <td>aarstimer-formgivningsfag</td>
    <td>Int</td>
    <td>Property for programme area to indicate annual hours (60-minute units) in programme areas under general studies (without design subjects) for pupils who have taken Vg1, general studies with design subjects</td>
    <td>0..1</td>
</tr>
<tr>
    <td>tilleggsopplysninger</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>Property for programme area to indicate additional administrative information</td>
    <td>0..*</td>
</tr>
<tr>
    <td><a href="foerste-semester">foerste-semester</a></td>
    <td>Object</a></td>
    <td>Reference to object (of type [[semester|eng_type_semester]]) to indicate from when the programme area is valid</td>
    <td>1</td>
</tr>
<tr>
    <td><a href="siste-semester">siste-semester</a></td>
    <td>Object</a></td>
    <td>Reference to object (of type [[semester|eng_type_semester]]) to indicate until when the programme area is valid</td>
    <td>0..1</td>
</tr>
<tr>
    <td>aarstrinn</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Reference object</a></td>
    <td>Reference to object of type [[aarstrinn|eng_type_aarstrinn]] to indicate at which year level the programme area can be taken</td>
    <td>1</td>
</tr>
<tr>
    <td>bygger-paa-programomraade</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Reference(s) to object(s) (of type [[programomraade|eng_type_programomraade]]) to indicate which programme area(s) this builds on</td>
    <td>0..*</td>
</tr>
<tr>
    <td>erstatter</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Reference(s) to object(s) (of type [[programomraade|eng_type_programomraade]]) to indicate which programme area(s) this replaces</td>
    <td>0..*</td>
</tr>
<tr>
    <td>erstattes-av</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Reference(s) to object(s) (of type [[programomraade|eng_type_programomraade]]) to indicate which programme area(s) this is replaced by</td>
    <td>0..*</td>
</tr>
<tr>
    <td>[[yrkestittel|property_yrkestittel]]</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>Property for programme area to indicate which occupational title this leads to</td>
    <td>0..*</td>
</tr>
<tr>
    <td>opplaeringssted</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#251-referansevariant-uten-egentlig-type">Referanseobjekt</a></td>
    <td>Property for programme area to indicate where the training takes place, either in "Skole" (school) or in "Bedrift" (company).<br> See <a href="https://sparql-data.udir.no/repositories/201906?query=PREFIX%20u%3A%20%3Chttp%3A%2F%2Fpsi.udir.no%2Fontologi%2Fkl06%2F%3E%0APREFIX%20d%3A%20%3Chttp%3A%2F%2Fpsi.udir.no%2Fkl06%2F%3E%0Aselect%20distinct%20%3Fo%20where%20%7B%20%0A%20%20%20%20%3Fs%20u%3Aopplaeringssted%20%3Fo%0A%7D">SPARQL query with available URI values</a></td>
    <td>0..*</td>
</tr>
<tr>
    <td>sluttkompetanse</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#251-referansevariant-uten-egentlig-type">Referanseobjekt</a></td>
    <td>Property for programme area to indicate whether the pupil/apprentice or practice candidate obtains general university admissions certification, vocational qualification or a trade or journeyman certificate after completing the education<br> See <a href="https://sparql-data.udir.no/repositories/201906?query=PREFIX%20u%3A%20%3Chttp%3A%2F%2Fpsi.udir.no%2Fontologi%2Fkl06%2F%3E%0APREFIX%20d%3A%20%3Chttp%3A%2F%2Fpsi.udir.no%2Fkl06%2F%3E%0Aselect%20distinct%20%3Fo%20where%20%7B%20%0A%20%20%20%20%3Fs%20u%3Asluttkompetanse%20%3Fo%20.%0A%7D">SPARQL query with available URI values</a></td>
    <td>0..*</td>
</tr>
<tr>
    <td>opplaeringstid</td>
    <td>String</td>
    <td>Property for programme area to indicate how many years of the apprenticeship the apprentice is in training, or how many years of training in school there are for a pupil.<br> See <a href="https://sparql-data.udir.no/repositories/201906?query=PREFIX%20u%3A%20%3Chttp%3A%2F%2Fpsi.udir.no%2Fontologi%2Fkl06%2F%3E%0APREFIX%20d%3A%20%3Chttp%3A%2F%2Fpsi.udir.no%2Fkl06%2F%3E%0Aselect%20distinct%20%3Fo%20where%20%7B%20%0A%20%20%20%20%3Fs%20u%3Aopplaeringstid%20%3Fo%20.%0A%7D">SPARQL query with available values</a></td>
    <td>0..1</td>
</tr>
<tr>
    <td>verdiskapingstid</td>
    <td>String</td>
    <td>Property for programme area to indicate how many years of the apprenticeship the apprentice creates products or services that the company can sell or offer to its customers or users.<br> See <a href="https://sparql-data.udir.no/repositories/201906?query=PREFIX%20u%3A%20%3Chttp%3A%2F%2Fpsi.udir.no%2Fontologi%2Fkl06%2F%3E%0APREFIX%20d%3A%20%3Chttp%3A%2F%2Fpsi.udir.no%2Fkl06%2F%3E%0Aselect%20distinct%20%3Fo%20where%20%7B%20%0A%20%20%20%20%3Fs%20u%3Averdiskapingstid%20%3Fo%20.%0A%7D">SPARQL query with available values</a></td>
    <td>0..1</td>
</tr>

</table>