> - Denne siden er en del av 
>    - [[More in depth|engMer-i-dybden]]
>    - [[Liste over alle typene i Grep]]
> - See also glossary lookup on [[fagtype]]<sup>@nob</sup>

<a name="fagtype"></a>
# 1. Fagtype (Subject type<sup>@eng</sup>)
###### Description
grouping of subjects according to the Udir-1 circular for a given year<br>
<a href="https://data.udir.no/kl06/v201906/fagtyper">List of subject types</a>:
- Felles programfag (Common programme subjects<sup>@eng</sup>)
- Fellesfag (Common core subjects<sup>@eng</sup>)
- Grunnskolefag (Primary school subject<sup>@eng</sup>)
- Individuell opplæringsplan (Individual subject curriculum<sup>@eng</sup>)
- Prosjekt til fordypning (In-depth study project<sup>@eng</sup>)
- Uspesifisert programfag (Unspecified programme subject<sup>@eng</sup>)
- Valgfag (Elective subject<sup>@eng</sup>)
- Valgfritt programfag (Elective programme subject<sup>@eng</sup>)
- Yrkesfaglig fordypning (Vocational specialization<sup>@eng</sup>)

**Note:** Source: Circular Udir-1.


###### Example
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/fagtyper/fagtype_felles_programfag
```
The response (abbreviated, "…" marks omitted content):
```json
{
  "kode": "fagtype_felles_programfag",
  "uri": "http://psi.udir.no/kl06/fagtype_felles_programfag",
  "url-data": "https://data.udir.no/kl06/v201906/fagtyper/fagtype_felles_programfag",
  "tittel": [
    {
      "spraak": "default",
      "verdi": "Felles programfag"
    },
    "…"
  ],
  "grep-type": "http://psi.udir.no/ontologi/kl06/fagtype",
  "status": "https://data.udir.no/kl06/v201906/status/status_publisert",
  "opplaeringsnivaa": {
    "kode": "opplaeringsnivaa_videregaaende",
    "url-data": "https://data.udir.no/kl06/v201906/opplaeringsnivaa/opplaeringsnivaa_videregaaende",
    "tittel": "Videregående opplæring"
  },
  "kortform": [
    {
      "spraak": "default",
      "verdi": "FP"
    },
    "…"
  ],
  …
}
```

###### In SPARQL
The grep-type is `u:fagtype` (`http://psi.udir.no/ontologi/kl06/fagtype`). The first ten instances:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?kode ?tittel WHERE {
  ?x a u:fagtype ;
     u:kode ?kode .
  OPTIONAL { ?x u:tittel ?tittel FILTER(lang(?tittel) = "default") }
} ORDER BY ?kode LIMIT 10
```
See [Grep's SPARQL service](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste) (in Norwegian) for how to run the query.

###### Properties, fagtype

<table>
<tr><th>Property</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>
<tr><td>id</td>
    <td>URI</td>
    <td>Globally unique identifier for the subject type</td>
    <td>1</td>
</tr>
<tr><td>kode</td>
    <td>String</td>
    <td>Locally unique identifier for the subject type</td>
    <td>1</td>
</tr>
<tr><td>url-data</td>
    <td>URI</td>
    <td>Unique URL-based link to detailed information about the subject type</td>
    <td>1</td>
</tr>
<tr><td>tittel</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>Title of the subject type</td>
    <td>1..*</td>
</tr>
<tr><td>grep-type</td>
    <td>URI</td>
    <td>Specifies the type to be "fagtype" (subject type<sup>@eng</sup>)</td>
    <td>1</td>
</tr>
<tr>
    <td>status</td>
    <td>URI</td>
    <td>Indicates whether the subject type is "publisert" (published<sup>@eng</sup>) or "utgått" ("expired"<sup>@eng</sup>)</td>
    <td>1</td>
</tr>
<tr><td>opplaeringsnivaa (teaching-level<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Reference object</a></td>
    <td>Reference to object (of type [[opplaeringsnivaa|eng_type_opplaeringsnivaa]]) which indicates in which level of education the subject type applies</td>
    <td>1</td>
</tr>
<tr><td>rekkefoelge (order<sup>@eng</sup>)</td>
    <td>Int</td>
    <td>Specifies where in the row the element is to be listed together with the other subject types</td>
    <td>1</td>
</tr>
<tr>
    <td>kortform</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>Short form of title</td>
    <td>0..*</td>
</tr>
<tr>
    <td>uri</td>
    <td>URI</td>
    <td>Unique URL-based identifier for the subject type</td>
    <td>1</td>
</tr>
<tr>
    <td>gyldig-fra</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Timestamp</a></td>
    <td>Property for the subject type to indicate from which date it is valid</td>
    <td>0..1</td>
</tr>
<tr>
    <td>gyldig-til</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Timestamp</a></td>
    <td>Property for the subject type to indicate the last date it is valid</td>
    <td>0..1</td>
</tr>
<tr>
    <td>sist-endret</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Timestamp</a></td>
    <td>Indicates when changes were last made to the data basis for the subject type</td>
    <td>1</td>
</tr>
</table>