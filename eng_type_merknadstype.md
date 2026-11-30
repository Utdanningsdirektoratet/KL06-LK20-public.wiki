> - This page is part of
>    - [[More in depth|engMer-i-dybden]]
>    - [[List of all types / classes in Grep|engListe-over-alle-typene-i-Grep]]
> - Norwegian version: [[merknadstype|type_merknadstype]]
> - See also glossary lookup on [[merknadstype]]<sup>@nob</sup>

<a name="merknadstype"></a>
# 1. merknadstype | note-type<sup>@eng</sup>
###### Description
category of note: subject note (fagmerknad) or diploma note (vitnemålsmerknad)

**Note:** Source: Udir's guidelines for completing diplomas and certificates of competence for upper secondary education (2026), chapter 3. A subject note (fagmerknad) concerns a subject; a diploma note (vitnemålsmerknad) concerns the education in general or the whole document.

Instances of this grep-type: see the <a href="https://data.udir.no/kl06/v201906/merknadstype">json array</a>.

###### Example
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/merknadstype/merknadstype_fagmerknad
```
The response (abbreviated, "…" marks omitted content):
```json
{
  "kode": "merknadstype_fagmerknad",
  "uri": "http://psi.udir.no/kl06/merknadstype_fagmerknad",
  "url-data": "https://data.udir.no/kl06/v201906/merknadstype/merknadstype_fagmerknad",
  "beskrivelse": [
    {
      "spraak": "default",
      "verdi": "Fagmerknad"
    },
    "…"
  ],
  "grep-type": "http://psi.udir.no/ontologi/kl06/merknadstype",
  "status": "https://data.udir.no/kl06/v201906/status/status_publisert",
  …
}
```

###### In SPARQL
The grep-type is `u:merknadstype` (`http://psi.udir.no/ontologi/kl06/merknadstype`). The first ten instances:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?kode ?beskrivelse WHERE {
  ?x a u:merknadstype ;
     u:kode ?kode .
  OPTIONAL { ?x u:beskrivelse ?beskrivelse FILTER(lang(?beskrivelse) = "default") }
} ORDER BY ?kode LIMIT 10
```
See [Grep's SPARQL service](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste) (in Norwegian) for how to run the query.

###### Properties, merknadstype

<table>
<tr><th>Property</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>

<tr><td>id</td>
    <td>UUID</td>
    <td>Globally unique identifier for the note type</td>
    <td>1</td>
</tr>
<tr><td>kode</td>
    <td>String</td>
    <td>Locally unique identifier for the note type</td>
    <td>1</td>
</tr>
<tr><td>uri</td>
    <td>URI</td>
    <td>Unique URL-based identifier for the note type</td>
    <td>1</td>
</tr>
<tr><td>url-data</td>
    <td>URI</td>
    <td>Unique URL-based link to detailed information about the note type</td>
    <td>1</td>
</tr>
<tr><td>beskrivelse</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>The note type's title</td>
    <td>1..*</td>
</tr>
<tr><td>kortform</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>Short form of title (currently not in use)</td>
    <td>0..*</td>
</tr>
<tr><td>grep-type</td>
    <td>URI</td>
    <td>Specifies the type to be "note type"</td>
    <td>1</td>
</tr>
<tr><td>sist-endret</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Timestamp</a></td>
    <td>Indicates when changes were last made to the data basis for the note type</td>
    <td>1</td>
</tr>

<tr><td>gyldig-fra</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Timestamp</a></td><td>Property for the note type to indicate from which date it is valid</td><td>0..1</td></tr>

<tr><td>gyldig-til</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Timestamp</a></td><td>Property for the note type to indicate the last date it is valid</td><td>0..1</td></tr>

<tr>
    <td>rekkefoelge</td>
    <td>Int</td>
    <td>Indicates position in the order when the element is listed together with others of the same type</td>
    <td>1</td>
</tr>
<tr>
    <td>status</td>
    <td>URI</td>
    <td>Indicates whether the note type is "publisert" (published) or "utgått" (expired)</td>
    <td>1</td>
</tr>
</table>