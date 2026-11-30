> - This page is part of
>    - [[More in depth|engMer-i-dybden]]
>    - [[List of all types / classes in Grep|engListe-over-alle-typene-i-Grep]]
> - Norwegian version: [[oppgave|type_oppgave]]
> - See also glossary lookup on [[oppgave]]<sup>@nob</sup>

<a name="oppgave"></a>
# 1. oppgave | examination-task<sup>@eng</sup>
###### Description
indication of whether an examination task is prepared centrally by the Norwegian Directorate for Education and Training or locally by the municipality or county authority

**Note:** Source: opplæringsforskrifta § 9-26 (for a centrally given examination, Udir prepares the examination tasks; for a locally given examination, the municipality or county authority does). The URI of the type is also used as a property.

Instances of this grep-type: see the <a href="https://data.udir.no/kl06/v201906/oppgave">json array</a>.

###### Example
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/oppgave/oppgave_lokal
```
The response (abbreviated, "…" marks omitted content):
```json
{
  "kode": "oppgave_lokal",
  "uri": "http://psi.udir.no/kl06/oppgave_lokal",
  "url-data": "https://data.udir.no/kl06/v201906/oppgave/oppgave_lokal",
  "beskrivelse": [
    {
      "spraak": "default",
      "verdi": "Lokal"
    },
    "…"
  ],
  "grep-type": "http://psi.udir.no/ontologi/kl06/oppgave",
  "status": "https://data.udir.no/kl06/v201906/status/status_publisert",
  …
}
```

###### In SPARQL
The grep-type is `u:oppgave` (`http://psi.udir.no/ontologi/kl06/oppgave`). The first ten instances:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?kode ?beskrivelse WHERE {
  ?x a u:oppgave ;
     u:kode ?kode .
  OPTIONAL { ?x u:beskrivelse ?beskrivelse FILTER(lang(?beskrivelse) = "default") }
} ORDER BY ?kode LIMIT 10
```
See [Grep's SPARQL service](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste) (in Norwegian) for how to run the query.

###### Properties, oppgave

<table>
<tr><th>Property</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>

<tr><td>id</td>
    <td>UUID</td>
    <td>Globally unique identifier for the examination task</td>
    <td>1</td>
</tr>
<tr><td>kode</td>
    <td>String</td>
    <td>Locally unique identifier for the examination task</td>
    <td>1</td>
</tr>
<tr><td>uri</td>
    <td>URI</td>
    <td>Unique URL-based identifier for the examination task</td>
    <td>1</td>
</tr>
<tr><td>url-data</td>
    <td>URI</td>
    <td>Unique URL-based link to detailed information about the examination task</td>
    <td>1</td>
</tr>
<tr><td>beskrivelse</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>The examination task's title</td>
    <td>1..*</td>
</tr>
<tr><td>kortform</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>Short form of title (currently not in use)</td>
    <td>0..*</td>
</tr>
<tr><td>grep-type</td>
    <td>URI</td>
    <td>Specifies the type to be "examination task"</td>
    <td>1</td>
</tr>
<tr><td>sist-endret</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Timestamp</a></td>
    <td>Indicates when changes were last made to the data basis for the examination task</td>
    <td>1</td>
</tr>

<tr><td>gyldig-fra</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Timestamp</a></td><td>Property for the examination task to indicate from which date it is valid</td><td>0..1</td></tr>

<tr><td>gyldig-til</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Timestamp</a></td><td>Property for the examination task to indicate the last date it is valid</td><td>0..1</td></tr>

<tr>
    <td>rekkefoelge</td>
    <td>Int</td>
    <td>Indicates position in the order when the element is listed together with others of the same type</td>
    <td>1</td>
</tr>
<tr>
    <td>status</td>
    <td>URI</td>
    <td>Indicates whether the examination task is "publisert" (published) or "utgått" (expired)</td>
    <td>1</td>
</tr>
</table>