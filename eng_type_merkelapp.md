> - This page is part of
>    - [[More in depth|engMer-i-dybden]]
>    - [[List of all types / classes in Grep|engListe-over-alle-typene-i-Grep]]
> - Norwegian version: [[merkelapp|type_merkelapp]]

<a name="merkelapp"></a>
# 1. merkelapp | tag<sup>@eng</sup>
###### Description
semantic tag that can be attached to subject codes, curricula, teaching subjects and programme areas for marking and filtering <a href="https://data.udir.no/kl06/v201906/merkelapper">tags (merkelapper)</a>.

**Note:** Examples of instances: "Valgfag", "For voksenopplæring", "Særløp".

###### Example
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/merkelapper/avviksfag
```
The response (abbreviated, "…" marks omitted content):
```json
{
  "kode": "avviksfag",
  "uri": "http://psi.udir.no/kl06/avviksfag",
  "url-data": "https://data.udir.no/kl06/v201906/merkelapper/avviksfag",
  "tittel": [
    {
      "spraak": "default",
      "verdi": "Avviksfag"
    },
    "…"
  ],
  "grep-type": "http://psi.udir.no/ontologi/kl06/merkelapp",
  "status": "https://data.udir.no/kl06/v201906/status/status_publisert",
  "tilknyttede-fag": [
    {
      "kode": "DAT4001",
      "url-data": "https://data.udir.no/kl06/v201906/fagkoder/DAT4001",
      "tittel": "Dataelektronikerfaget"
    },
    "… 18 in total"
  ],
  "tilknyttede-laereplaner": [
    {
      "kode": "ELE3-02",
      "url-data": "https://data.udir.no/kl06/v201906/laereplaner/ELE3-02",
      "tittel": "Læreplan i elektrikerfaget Vg3 / opplæring i bedrift"
    },
    "… 3 in total"
  ],
  "kan-knyttes-til-fag": true,
  "kan-knyttes-til-laereplan": true,
  …
}
```

###### In SPARQL
The grep-type is `u:merkelapp` (`http://psi.udir.no/ontologi/kl06/merkelapp`). The first ten instances:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?kode ?tittel WHERE {
  ?x a u:merkelapp ;
     u:kode ?kode .
  OPTIONAL { ?x u:tittel ?tittel FILTER(lang(?tittel) = "default") }
} ORDER BY ?kode LIMIT 10
```
See [Grep's SPARQL service](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste) (in Norwegian) for how to run the query.

###### Properties, merkelapp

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
    <td>Globally unique identifier for the tag</td>
    <td>1</td>
</tr>
<tr>
    <td>kode</td>
    <td>String</td>
    <td>Locally unique identifier for the tag</td>
    <td>1</td>
</tr>
<tr>
    <td>uri</td>
    <td>URI</td>
    <td>Globally unique URL-based identifier for the tag</td>
    <td>1</td>
</tr>
<tr>
    <td>url-data</td>
    <td>URI</td>
    <td>Unique URL-based link to detailed information about the tag</td>
    <td>1</td>
</tr>
<tr>
    <td>tittel</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>The title of the tag</td>
    <td>1..*</td>
</tr>
<tr>
    <td>grep-type</td>
    <td>URI</td>
    <td>Specifies the type to be "merkelapp"</td>
    <td>1</td>
</tr>
<tr>
    <td>tilknyttede-fag</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Reference(s) to objects (of type [[fagkode|eng_type_fagkode]]) indicating which subject codes are marked with this tag</td>
    <td>0..*</td>
</tr>
<tr>
    <td>tilknyttede-laereplaner</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Reference(s) to objects (of type [[laereplan (LK06)|eng_type_laereplan]] or [[laereplan_lk20|eng_type_laereplan_lk20]]) indicating which curricula are marked with this tag</td>
    <td>0..*</td>
</tr>
<tr>
    <td>tilknyttede-programomraader</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Reference(s) to objects (of type [[programomraade|eng_type_programomraade]]) indicating which programme areas are marked with this tag</td>
    <td>0..*</td>
</tr>
<tr>
    <td>kan-knyttes-til-fag</td>
    <td>Boolean</td>
    <td>Whether the tag can be used to mark subject codes or not</td>
    <td>1</td>
</tr>
<tr>
    <td>kan-knyttes-til-laereplan</td>
    <td>Boolean</td>
    <td>Whether the tag can be used to mark curricula or not</td>
    <td>1</td>
</tr>
<tr>
    <td>kan-knyttes-til-programomraade</td>
    <td>Boolean</td>
    <td>Whether the tag can be used to mark programme areas or not</td>
    <td>1</td>
</tr>
<tr>
    <td>gyldig-fra</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Timestamp</a></td>
    <td>Property for the tag to indicate from which date it is valid</td>
    <td>0..1</td>
</tr>
<tr>
    <td>gyldig-til</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Timestamp</a></td>
    <td>Property for the tag to indicate the last date it is valid</td>
    <td>0..1</td>
</tr>
<tr>
    <td>sist-endret</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Timestamp</a></td>
    <td>Indicates when changes were last made to the data basis for the tag</td>
    <td>1</td>
</tr>
<tr>
    <td>status</td>
    <td>URI</td>
    <td>Indicates whether the tag is "publisert" (published) or "utgått" (expired)</td>
    <td>1</td>
</tr>
<tr>
    <td>kortform</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>Short form of title</td>
    <td>0..*</td>
</tr>
<tr>
    <td>rekkefoelge</td>
    <td>Int</td>
    <td>Indicates position in the order when the element is listed together with others of the same type</td>
    <td>1</td>
</tr>
</table>
