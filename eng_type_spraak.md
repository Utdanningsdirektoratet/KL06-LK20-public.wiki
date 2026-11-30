> - This page is part of
>    - [[More in depth|engMer-i-dybden]]
>    - [[List of all types / classes in Grep|engListe-over-alle-typene-i-Grep]]
> - Norwegian version: [[spraak|type_spraak]]

<a name="spraak"></a>
# 1. spraak | language<sup>@eng</sup>
###### Description
digital representation in Grep of a language or written standard that a curriculum is available in, or that text in Grep is written in, identified by an ISO 639 code

**Note:** Instances: Bokmål (nob), Nynorsk (nno), North Sami (sme), English (eng), Lule Sami (smj), South Sami (sma), French (fra), German (deu), Spanish (spa) and Italian (ita). Currently only nob, nno, eng, sme, sma and smj are used in "tilgjengelige-spraak" on curricula.

Instances of this grep-type: <a href="https://data.udir.no/kl06/v201906/spraak">https://data.udir.no/kl06/v201906/spraak</a>.

###### Example
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/spraak/nob
```
The response (abbreviated, "…" marks omitted content):
```json
{
  "kode": "nob",
  "uri": "http://psi.udir.no/kl06/nob",
  "url-data": "https://data.udir.no/kl06/v201906/spraak/nob",
  "tittel": [
    {
      "spraak": "default",
      "verdi": "Bokmål"
    },
    "…"
  ],
  "grep-type": "http://psi.udir.no/ontologi/kl06/spraak",
  "status": "https://data.udir.no/kl06/v201906/status/status_publisert",
  …
}
```

###### In SPARQL
The grep-type is `u:spraak` (`http://psi.udir.no/ontologi/kl06/spraak`). The first ten instances:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?kode ?tittel WHERE {
  ?x a u:spraak ;
     u:kode ?kode .
  OPTIONAL { ?x u:tittel ?tittel FILTER(lang(?tittel) = "default") }
} ORDER BY ?kode LIMIT 10
```
See [Grep's SPARQL service](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste) (in Norwegian) for how to run the query.

###### Properties, spraak

<table>
<tr>
    <th>Property</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>
<tr>
    <td>id</td>
    <td>URI</td>
    <td>Globally unique identifier for the language (a URI, e.g. <code>http://psi.oasis-open.org/iso/639/#nob</code>)</td>
    <td>1</td>
</tr>
<tr>
    <td>kode</td>
    <td>String</td>
    <td>Locally unique identifier for the language</td>
    <td>1</td>
</tr>
<tr>
    <td>uri</td>
    <td>URI</td>
    <td>Globally unique URL-based identifier for the language</td>
    <td>1</td>
</tr>
<tr>
    <td>url-data</td>
    <td>URI</td>
    <td>Unique URL-based link to detailed information about the language</td>
    <td>1</td>
</tr>
<tr>
    <td>kortform</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>Short form of the language's title (currently not in use, so the array is empty)</td>
    <td>0..*</td>
</tr>
<tr>
    <td>tittel</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>The language's title</td>
    <td>1..*</td>
</tr>
<tr>
    <td>grep-type</td>
    <td>URI</td>
    <td>Specifies the type to be "spraak"</td>
    <td>1</td>
</tr>
<tr>
    <td>status</td>
    <td>URI</td>
    <td>Indicates whether the language is "publisert" (published) or "utgått" (expired)</td>
    <td>1</td>
</tr>
<tr>
    <td>rekkefoelge</td>
    <td>Int</td>
    <td>Indicates position in the order when the element is listed together with others of the same type</td>
    <td>1</td>
</tr>
<tr>
    <td>gyldig-fra</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Timestamp</a></td>
    <td>Property for the language to indicate from which date it is valid</td>
    <td>0..1</td>
</tr>
<tr>
    <td>gyldig-til</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Timestamp</a></td>
    <td>Property for the language to indicate the last date it is valid</td>
    <td>0..1</td>
</tr>
<tr>
    <td>sist-endret</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Timestamp</a></td>
    <td>Indicates when changes were last made to the data basis for the language</td>
    <td>1</td>
</tr>
</table>
