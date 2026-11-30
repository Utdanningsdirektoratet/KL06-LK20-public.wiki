> - This page is part of
>    - [[More in depth|engMer-i-dybden]]
>    - [[List of all types / classes in Grep|engListe-over-alle-typene-i-Grep]]
> - See also [GREPF-1403](GREPF-1403#english) (dated history)

<!-- <br>&#128679; &#128679; &#128679; This page is not finished...  &#128679; &#128679; &#128679;
-->

<a name="tidligere_navn"></a>
# 1. tidligere_navn | previous-name<sup>@eng</sup>
###### Description
information about the previous title, name or wording of an education programme, programme area or note, with the period it applied and a reference to the object that applies today

Instances of this grep-type: see the <a href="https://data.udir.no/kl06/v201906/tidligere-navn">json array</a>.

###### Example
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/tidligere-navn/tidligere_navn_1
```
The response (abbreviated, "…" marks omitted content):
```json
{
  "kode": "tidligere_navn_1",
  "uri": "http://psi.udir.no/kl06/tidligere_navn_1",
  "url-data": "https://data.udir.no/kl06/v201906/tidligere-navn/tidligere_navn_1",
  "tittel": [
    {
      "spraak": "default",
      "verdi": "Helse- og sosialfag"
    },
    "…"
  ],
  "grep-type": "http://psi.udir.no/ontologi/kl06/tidligere_navn",
  "status": "https://data.udir.no/kl06/v201906/status/status_publisert",
  "tidligere-navn-for": {
    "kode": "HS",
    "url-data": "https://data.udir.no/kl06/v201906/utdanningsprogram/HS",
    "tittel": "Helse- og oppvekstfag"
  },
  …
}
```

###### In SPARQL
The grep-type is `u:tidligere_navn` (`http://psi.udir.no/ontologi/kl06/tidligere_navn`). The first ten instances:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?kode ?tittel WHERE {
  ?x a u:tidligere_navn ;
     u:kode ?kode .
  OPTIONAL { ?x u:tittel ?tittel FILTER(lang(?tittel) = "default") }
} ORDER BY ?kode LIMIT 10
```
See [Grep's SPARQL service](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste) (in Norwegian) for how to run the query.

###### Properties, tidligere_navn

<table>
<tr><th>Property</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>
<tr>
    <td>id</td>
    <td>UUID</td>
    <td>Globally unique identifier for the previous name</td>
    <td>1</td>
</tr>
<tr>
    <td>kode</td>
    <td>String</td>
    <td>Locally unique identifier for the previous name</td>
    <td>1</td>
</tr>
<tr>
    <td>uri</td>
    <td>URI</td>
    <td>Globally unique URL-based identifier for the previous name</td>
    <td>1</td>
</tr>
<tr>
    <td>url-data</td>
    <td>URI</td>
    <td>Unique URL-based link to detailed information about the previous name</td>
    <td>1</td>
</tr>
<tr>
    <td>tittel</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>The previous name's title</td>
    <td>1..*</td>
</tr>
<tr>
    <td>grep-type</td>
    <td>URI</td>
    <td>Specifies the type to be "previous name"</td>
    <td>1</td>
</tr>
<tr>
    <td>status</td>
    <td>URI</td>
    <td>Indicates whether the semester is "publisert" (published) or "utgått" (expired)</td>
    <td>1</td>
</tr>
<tr>
    <td>sist-endret</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Timestamp</a></td><td>Indicates when changes were last made to the data basis for the previous name</td>
    <td>1</td>
</tr>
<tr>
    <td>tidligere-navn-for</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Reference object</a></td>
    <td>Reference to object of type [[utdanningsprogram|eng_type_utdanningsprogram]], [[programomraade|eng_type_programomraade]] or [[merknad|eng_type_merknad]] that this is the previous name of</td>
    <td>1</td>
</tr>
</table>