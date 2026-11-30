> - Denne siden er en del av 
>    - [[More in depth|engMer-i-dybden]]
>    - [[Liste over alle typene i Grep]]
> - See also glossary lookup on [[hovedområde]] (main-area<sup>@eng</sup>)


<a name="hovedomraade"></a>
# 1. hovedomraade (main-area<sup>@eng</sup>)
###### Description
part of a curriculum (LK06) that divides the academic content into logical blocks <a href="https://data.udir.no/kl06/v201906/hovedomraader">See list of instances of main subject areas</a>.

Note that this type does not have the property 'status', since the status follows the status of the associated curriculum. In REST we also have no back-reference to the associated curriculum. Instead, start from the curriculum's reference to its main areas (this can easily be solved with SPARQL queries, e.g. as in <a href="https://sparql-data.udir.no/repositories/201906?query=PREFIX%20u%3A%20%3Chttp%3A%2F%2Fpsi.udir.no%2Fontologi%2Fkl06%2F%3E%0APREFIX%20d%3A%20%3Chttp%3A%2F%2Fpsi.udir.no%2Fkl06%2F%3E%0Aselect%20*%20where%20%7B%20%0A%09d%3AHO1520%20%5Eu%3Ahovedomraader-i-kontekst-av-kompetansemaalsett%2Fu%3Atilhoerer-laereplan%20%3Fcurriculum%0A%7D%20limit%20100%20%0A%23%20Explanation%3A%0A%23%20%5E%20%3D%20denotes%20the%20inverse%20path%2C%20i.e.%20from%20object%20to%20subject%2C%20thus%2C%20it's%20equivalent%20to%0A%23%20%2F%20%3D%20punctuation%20for%20for%20property%20path%0A%23%20d%3AHO1520%20%3D%20psi%20to%20a%20given%20main-subject%20area%20(you%20can%20replace%20this%20with%20a%20variable%20in%20your%20system%0A%23%20hovedomraader-i-kontekst-av-kompetansemaalsett%20%3D%20main-area-in-context-of-comtetence-aim-set%0A%23%20tilhoerer-laereplan%20%3D%20belongs-to-curriculum)">this query</a>)

###### Example
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/hovedomraader/HO830
```
The response (abbreviated, "…" marks omitted content):
```json
{
  "kode": "HO830",
  "uri": "http://psi.udir.no/kl06/HO830",
  "url-data": "https://data.udir.no/kl06/v201906/hovedomraader/HO830",
  "tittel": [
    {
      "spraak": "default",
      "verdi": "Produksjon"
    },
    "…"
  ],
  "beskrivelse": [
    {
      "spraak": "nno",
      "verdi": "<p class=\"grep\">Hovudområdet handlar om overflatebehandling av ubehandla og behandla underlag, både utvendig og innvendig. Det omfattar også vurdering av eigenskapar, tilstand og bruksområde for underlaga. Val og bruk av verktøy og materiale inngår også i hovudområdet. Helse, miljø og tryggleik og kvalitetssikring står sentralt.   </p>"
    }
  ],
  "grep-type": "http://psi.udir.no/ontologi/kl06/hovedomraade",
  …
}
```

###### In SPARQL
The grep-type is `u:hovedomraade` (`http://psi.udir.no/ontologi/kl06/hovedomraade`). The first ten instances:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?kode ?tittel WHERE {
  ?x a u:hovedomraade ;
     u:kode ?kode .
  OPTIONAL { ?x u:tittel ?tittel FILTER(lang(?tittel) = "default") }
} ORDER BY ?kode LIMIT 10
```
See [Grep's SPARQL service](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste) (in Norwegian) for how to run the query.

###### Properties, hovedomraade

<table>
<tr><th>Property</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>
<tr>
    <td>id</td>
    <td>UUID</td>
    <td>Globally unique identifier for the main area</td>
    <td>1</td>
</tr>
<tr>
<td>kode</td>
    <td>String</td>
    <td>Locally unique identifier for the main area</td>
    <td>1</td></tr>
<tr>
<td>uri</td>
    <td>URI</td>
    <td>Globally unique URL-based identifier for the main area</td>
    <td>1</td>
</tr>
<tr>
    <td>url-data</td>
    <td>URI</td>
    <td>Globally unique URL-based link to detailed information about the main area</td>
    <td>1</td>
</tr>
<tr>
    <td>tittel (title<sup>@eng</sup>)</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>Title of the main area</td>
    <td>1..*</td>
</tr>
<tr>
    <td>grep-type</td>
    <td>URI</td>
    <td>Specifies the type to be "hovedomraade"</td>
    <td>1</td></tr>
<tr>
    <td>beskrivelse (description<sup>@eng</sup>)</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>Description of the main area</td>
    <td>0..*</td></tr>
<tr>
    <td>underliggende-hovedomraader (underlying main area<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Array of any main areas that are hierarchically below this one (in use exceptionally).<br>
    Follows the usual reference method, but also has an order statement to indicate where in the order the referenced main area is in relation to the others in the array.
    </td>
    <td>0..*</td>
</tr>
</table>