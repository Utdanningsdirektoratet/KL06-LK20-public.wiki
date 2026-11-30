> - This page is part of
>    - [[More in depth|engMer-i-dybden]]
>    - [[List of all types / classes in Grep|engListe-over-alle-typene-i-Grep]]
> - See also glossary lookup on [[kompetansemålsett]]


<a name="kompetansemaalsett"></a>
# 1. kompetansemaalsett (competence_aim_set<sup>@eng</sup>)
###### Description
digital representation in Grep of a set of competence aims in a curriculum according to the Knowledge Promotion (LK06)

**Note:** Technical edition in Grep of the superordinate concept [[udir:Kompetansemaalsett|eng_udir_Kompetansemaalsett]]. See [[Superordinate concepts in the Udir namespace|engOverbegrep-under-Udir-navnerommet]] for what the superordinate concepts are. In LK06 the competence aims in a set are grouped under main areas.

See also [[kompetansemaalsett_lk20|eng_type_kompetansemaalsett_lk20]]

Instances of this grep-type: see the <a href="https://data.udir.no/kl06/v201906/kompetansemaalsett">json array</a>.

###### Example
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/kompetansemaalsett/KMS1000
```
The response (abbreviated, "…" marks omitted content):
```json
{
  "kode": "KMS1000",
  "uri": "http://psi.udir.no/kl06/KMS1000",
  "url-data": "https://data.udir.no/kl06/v201906/kompetansemaalsett/KMS1000",
  "tittel": [
    {
      "spraak": "default",
      "verdi": "Kompetansemål etter Vg2 - studieforberedende utdanningsprogram"
    },
    "…"
  ],
  "grep-type": "http://psi.udir.no/ontologi/kl06/kompetansemaalsett",
  "etter-fag": [
    {
      "kode": "NOR3Z22",
      "url-data": "https://data.udir.no/kl06/v201906/opplaeringsfag/NOR3Z22",
      "tittel": "Norsk for elever med samisk som førstespråk vg2 studieforberedende utdanningsprogram"
    }
  ],
  "hovedomraader-i-kontekst-av-kompetansemaalsett": [
    {
      "kode": "HO1485",
      "url-data": "https://data.udir.no/kl06/v201906/hovedomraader/HO1485"
    },
    "… 3 in total"
  ],
  "kompetansemaal": [
    {
      "kode": "K16325",
      "url-data": "https://data.udir.no/kl06/v201906/kompetansemaal/K16325",
      "tittel": "referere på norsk muntlige samiske tekster om dagligdagse situasjoner og saker som angår skolen"
    },
    "… 14 in total"
  ],
  "tilhoerer-laereplan": {
    "kode": "NOR3-03",
    "url-data": "https://data.udir.no/kl06/v201906/laereplaner/NOR3-03",
    "tittel": "Læreplan i norsk for elever med samisk som førstespråk"
  },
  …
}
```

###### In SPARQL
The grep-type is `u:kompetansemaalsett` (`http://psi.udir.no/ontologi/kl06/kompetansemaalsett`). The first ten instances:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?kode ?tittel WHERE {
  ?x a u:kompetansemaalsett ;
     u:kode ?kode .
  OPTIONAL { ?x u:tittel ?tittel FILTER(lang(?tittel) = "default") }
} ORDER BY ?kode LIMIT 10
```
See [Grep's SPARQL service](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste) (in Norwegian) for how to run the query.

###### Properties, kompetansemaalsett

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
    <td>Globally unique identifier for the competence aim set</td>
    <td>1</td>
</tr>
<tr>
    <td>kode (code<sup>@eng</sup>)</td>
    <td>String</td>
    <td>Locally unique identifier for the competence aim set</td>
    <td>1</td>
</tr>
<tr>
    <td>uri</td>
    <td>URI</td>
    <td>Globally unique URL-based identifier for the competence aim set</td>
    <td>1</td>
</tr>
<tr>
    <td>url-data</td>
    <td>URI</td>
    <td>Globally unique URL-based link to detailed information about the competence aim set</td>
    <td>1</td>
</tr>
<tr>
    <td>tittel (title<sup>@eng</sup>)</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">language versioned text</a></td>
    <td>Title of the competence aim set</td><td>1..*</td></tr>
<tr>
    <td>grep-type</td>
    <td>URI</td>
    <td>SSSpecifies the type to be "kompetansemaalsett"</td>
    <td>1</td>
</tr>
<tr>
    <td>etter-fag</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Reference(s) to object(s) (of the type [[opplaeringsfag|eng_type_opplaeringsfag]]) that indicate what a group of pupils / apprentices / private candidates who are connected to this competence aim set are to be taught (acts as a bridge between the subject code and the curriculum sphere)</td>
    <td>0..*</td>
</tr>
<tr>
    <td>programfag</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Reference object</a></td>
    <td>Reference to object (of the type [[programfag|eng_type_programfag]]) that indicates which programme subject it belongs to</td>
    <td>0..1</td>
</tr>
<tr>
    <td>hovedomraader-i-kontekst-av-kompetansemaalsett (main-areas-in-context-of-competence-aim-set<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Reference(s) to object(s) (of the type [[hovedomraade|eng_type_hovedomraade]]) which indicates which main area(s) it contains</td>
    <td>0..*</td>
</tr>
<tr>
    <td>kompetansemaal (competence-aims<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Reference(s) to objects (of the type [[kompetansemaal|eng_type_kompetansemaal]]) which indicate which competence aims belong to the competence aim set. Each reference also has <code>rekkefoelge</code> (the position of the competence aim in the set) and <code>tilhoerer-hovedomraade</code> (reference to the main area the competence aim is listed under)</td>
    <td>1..*</td>
</tr>
<tr>
    <td>tilhoerer-laereplan(belongs-to-curriculum<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Reference object</a></td>
    <td>Reference to an object (of type [[laereplan|eng_type_laereplan]])  to indicate which curriculum the competence aim set belongs to</td>
    <td>1</td>
</tr>
<tr>
    <td>maal-for-kompetansemaalene-overskrift (goal-for-the-competence-aims-headline<sup>@eng</sup>)</td><td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-23-språkversjonert-tekst">language versioned text</a></td><td>The text (language versioned) that appears as a preamble under the competence aim heading in the curriculum, and which introduces the list of competence aims that belong to the competence aim set.<br>
Example: "Mål for opplæringen er at eleven skal kunne"<sup>@nob</sup>, "The pupil is expected to be able to"<sup>@eng</sup></td>
    <td>1..*</td>
</tr>
<tr>
    <td>benyttes-paa-aarstrinn (used-at-year-levels<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>List of year levels to which this competence aim set applies</td>
    <td>0..*</td>
</tr>
<tr>
    <td>etter-aarstrinn</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of references</a></td>
    <td>Property for competence aim set, indicating by what year the learner will have acquired the competences described by the set.</td>
    <td>0..*</td>
</tr>
</table>
