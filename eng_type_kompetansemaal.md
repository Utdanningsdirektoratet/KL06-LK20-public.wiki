> - This page is part of
>    - [[More in depth|engMer-i-dybden]]
>    - [[List of all types / classes in Grep|engListe-over-alle-typene-i-Grep]]
> - See also glossary lookup on [[kompetansemål]]<sup>@nob</sup>


<a name="kompetansemaal"></a>
# 1. kompetansemaal (competence_aim<sup>@eng</sup>)
###### Description 
digital representation in Grep of a competence aim in a curriculum according to the Knowledge Promotion (LK06)

**Note:** Technical edition in Grep of the superordinate concept [[udir:Kompetansemaal|eng_udir_Kompetansemaal]]. See [[Superordinate concepts in the Udir namespace|engOverbegrep-under-Udir-navnerommet]] for what the superordinate concepts are.

Instances of this grep-type: see the <a href="https://data.udir.no/kl06/v201906/kompetansemaal">json array</a>.

###### Example
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/kompetansemaal/K18067
```
The response (abbreviated, "…" marks omitted content):
```json
{
  "kode": "K18067",
  "uri": "http://psi.udir.no/kl06/K18067",
  "url-data": "https://data.udir.no/kl06/v201906/kompetansemaal/K18067",
  "tittel": [
    {
      "spraak": "default",
      "verdi": "gjøre rede for hvordan datamaskiner og programmer fungerer, inkludert et utvalg utbredte programmeringsspråk o…"
    },
    "…"
  ],
  "grep-type": "http://psi.udir.no/ontologi/kl06/kompetansemaal",
  "status": "https://data.udir.no/kl06/v201906/status/status_publisert",
  "laereplan-referanser": [
    {
      "kode": "PRG1-01",
      "url-data": "https://data.udir.no/kl06/v201906/laereplaner/PRG1-01",
      "tittel": "Forsøkslæreplan i valgfag programmering"
    }
  ],
  …
}
```

###### In SPARQL
The grep-type is `u:kompetansemaal` (`http://psi.udir.no/ontologi/kl06/kompetansemaal`). The first ten instances:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?kode ?tittel WHERE {
  ?x a u:kompetansemaal ;
     u:kode ?kode .
  OPTIONAL { ?x u:tittel ?tittel FILTER(lang(?tittel) = "default") }
} ORDER BY ?kode LIMIT 10
```
See [Grep's SPARQL service](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste) (in Norwegian) for how to run the query.

###### Properties, kompetansemaal

<table>
<tr>
    <th>Property</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>
<tr>
    <td>id</td>
    <td>UUID</td>
    <td>Globally unique identifier for the competence aim</td>
    <td>1</td>
</tr>
<tr>
    <td>kode (code<sup>@eng</sup>)</td>
    <td>String</td>
    <td>Locally unique identifier for the competence aim</td>
    <td>1</td>
</tr>
<tr>
    <td>uri</td>
    <td>URI</td>
    <td>Globally unique URL-based identifier for the competence aim</td>
    <td>1</td>
</tr>
<tr>
    <td>url-data</td>
    <td>URI</td>
    <td>Globally unique URL-based link to detailed information about the competence aim</td>
    <td>1</td>
</tr>
<tr>
    <td>tittel (title<sup>@eng</sup>)</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">language versioned regulatory text</a></td>
    <td>Title of the competence aim</td><td>1..*</td></tr>
<tr>
    <td>grep-type</td>
    <td>URI</td>
    <td>SSSpecifies the type to be "kompetansemaal"</td>
    <td>1</td>
</tr>
<tr>
    <td>status</td>
    <td>URI</td>
    <td>Indicates whether the competence aim is "publisert" (published<sup>@eng</sup>) or "utgått" ("expired"<sup>@eng</sup>)</td>
    <td>1</td>
</tr>
<tr>
    <td>sist-endret (last-modified<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Timestamp</a></td>
    <td>Indicates when changes were last made to the data basis for the competence aim</td>
    <td>1</td>
</tr>
<tr>
    <td>laereplan-referanser (curriculum references<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Reference to object(s) (of type [[laereplan|eng_type_laereplan]] (curriculum<sup>@eng</sup>)) to indicate which curriculum / curricula the competence aim belongs to</td>
    <td>1..*</td>
</tr>
</table>