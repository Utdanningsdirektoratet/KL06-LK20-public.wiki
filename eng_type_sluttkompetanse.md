> - This page is part of
>    - [[More in depth|engMer-i-dybden]]
>    - [[List of all types / classes in Grep|engListe-over-alle-typene-i-Grep]]
> - Norwegian version: [[sluttkompetanse|type_sluttkompetanse]]
> - See also glossary lookup on [[sluttkompetanse]]<sup>@nob</sup>

<a name="sluttkompetanse"></a>
# 1. sluttkompetanse | final-competence<sup>@eng</sup>
###### Description
qualification a pupil, apprentice or practice candidate obtains after graduation: general university admissions certification, vocational qualification, trade or journeyman certificate

Instances of this grep-type: see the <a href="https://data.udir.no/kl06/v201906/sluttkompetanse">json array</a>.

###### Example
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/sluttkompetanse/sluttkompetanse_studiekompetanse
```
The response (abbreviated, "…" marks omitted content):
```json
{
  "kode": "sluttkompetanse_studiekompetanse",
  "uri": "http://psi.udir.no/kl06/sluttkompetanse_studiekompetanse",
  "url-data": "https://data.udir.no/kl06/v201906/sluttkompetanse/sluttkompetanse_studiekompetanse",
  "beskrivelse": [
    {
      "spraak": "default",
      "verdi": "Studiekompetanse"
    },
    "…"
  ],
  "grep-type": "http://psi.udir.no/ontologi/kl06/sluttkompetanse",
  "status": "https://data.udir.no/kl06/v201906/status/status_publisert",
  "kortform": [
    {
      "spraak": "default",
      "verdi": "Studiekompetanse"
    },
    "…"
  ],
  …
}
```

###### In SPARQL
The grep-type is `u:sluttkompetanse` (`http://psi.udir.no/ontologi/kl06/sluttkompetanse`). The first ten instances:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?kode ?beskrivelse WHERE {
  ?x a u:sluttkompetanse ;
     u:kode ?kode .
  OPTIONAL { ?x u:beskrivelse ?beskrivelse FILTER(lang(?beskrivelse) = "default") }
} ORDER BY ?kode LIMIT 10
```
See [Grep's SPARQL service](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste) (in Norwegian) for how to run the query.

###### Properties, sluttkompetanse

<table>
<tr><th>Property</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>

<tr><td>id</td>
    <td>UUID</td>
    <td>Globally unique identifier for the final competence</td>
    <td>1</td>
</tr>
<tr><td>kode</td>
    <td>String</td>
    <td>Locally unique identifier for the final competence</td>
    <td>1</td>
</tr>
<tr><td>uri</td>
    <td>URI</td>
    <td>Unique URL-based identifier for the final competence</td>
    <td>1</td>
</tr>
<tr><td>url-data</td>
    <td>URI</td>
    <td>Unique URL-based link to detailed information about the final competence</td>
    <td>1</td>
</tr>
<tr><td>beskrivelse</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>The final competence's title</td>
    <td>1..*</td>
</tr>
<tr><td>kortform</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>Short form of title</td>
    <td>1..*</td>
</tr>
<tr><td>grep-type</td>
    <td>URI</td>
    <td>Specifies the type to be "final competence"</td>
    <td>1</td>
</tr>
<tr><td>sist-endret</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Timestamp</a></td>
    <td>Indicates when changes were last made to the data basis for the final competence</td>
    <td>1</td>
</tr>

<tr><td>gyldig-fra</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Timestamp</a></td><td>Property for the final competence to indicate from which date it is valid</td><td>0..1</td></tr>

<tr><td>gyldig-til</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Timestamp</a></td><td>Property for the final competence to indicate the last date it is valid</td><td>0..1</td></tr>

<tr>
    <td>rekkefoelge</td>
    <td>Int</td>
    <td>Indicates position in the order when the element is listed together with others of the same type</td>
    <td>1</td>
</tr>
<tr>
    <td>status</td>
    <td>URI</td>
    <td>Indicates whether the final competence is "publisert" (published) or "utgått" (expired)</td>
    <td>1</td>
</tr>
</table>