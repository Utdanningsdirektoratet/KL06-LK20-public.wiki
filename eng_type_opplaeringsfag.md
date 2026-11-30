> - This page is part of
>    - [[More in depth|engMer-i-dybden]]
>    - [[List of all types / classes in Grep|engListe-over-alle-typene-i-Grep]]
> - Norwegian version: [[opplaeringsfag|type_Opplaeringsfag]]

<a name="opplaeringsfag"></a>
# 1. opplaeringsfag | teaching-subject<sup>@eng</sup>
###### Description
subject at a given year level that links the curriculum's competence aim sets to subject codes and programme area, and that specifies what a group of pupils, apprentices, practice candidates or participants is to be taught

**Note:** Teaching subject is not an official concept in the Knowledge Promotion, but a concept constructed by the Grep team as structural "glue" between the curriculum sphere and the administrative code lists.

Instances of this grep-type: <a href="https://data.udir.no/kl06/v201906/opplaeringsfag">https://data.udir.no/kl06/v201906/opplaeringsfag</a>.

###### Example
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/opplaeringsfag/AKT2Z05
```
The response (abbreviated, "…" marks omitted content):
```json
{
  "kode": "AKT2Z05",
  "uri": "http://psi.udir.no/kl06/AKT2Z05",
  "url-data": "https://data.udir.no/kl06/v201906/opplaeringsfag/AKT2Z05",
  "tittel": [
    {
      "spraak": "default",
      "verdi": "Administrasjon"
    },
    "…"
  ],
  "grep-type": "http://psi.udir.no/ontologi/kl06/opplaeringsfag",
  "status": "https://data.udir.no/kl06/v201906/status/status_publisert",
  "programomraader-referanse": [
    {
      "kode": "HSAKT2----",
      "url-data": "https://data.udir.no/kl06/v201906/programomraader/HSAKT2----",
      "tittel": "Aktivitør"
    }
  ],
  "laereplan-referanse": [
    {
      "kode": "AKT02-04",
      "url-data": "https://data.udir.no/kl06/v201906/laereplaner-lk20/AKT02-04",
      "tittel": "Læreplan i vg2 aktivitør"
    }
  ],
  "fagkode-referanser": [
    {
      "kode": "AKT2004",
      "url-data": "https://data.udir.no/kl06/v201906/fagkoder/AKT2004",
      "tittel": "Administrasjon"
    },
    "… 2 in total"
  ],
  "fagtype": {
    "kode": "fagtype_felles_programfag",
    "url-data": "https://data.udir.no/kl06/v201906/fagtyper/fagtype_felles_programfag",
    "tittel": "Felles programfag"
  },
  …
}
```

###### In SPARQL
The grep-type is `u:opplaeringsfag` (`http://psi.udir.no/ontologi/kl06/opplaeringsfag`). The first ten instances:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?kode ?tittel WHERE {
  ?x a u:opplaeringsfag ;
     u:kode ?kode .
  OPTIONAL { ?x u:tittel ?tittel FILTER(lang(?tittel) = "default") }
} ORDER BY ?kode LIMIT 10
```
See [Grep's SPARQL service](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste) (in Norwegian) for how to run the query.

###### Properties, opplaeringsfag

<table>
<tr><th>Property</th><th>Type</th><th>Description</th><th>Multiplicity</th></tr>

<tr><td>id</td><td>UUID</td><td>Globally unique identifier for the teaching subject</td><td>1</td></tr>

<tr><td>kode</td><td>String</td><td>Locally unique identifier for the teaching subject</td><td>1</td></tr>

<tr><td>uri</td><td>URI</td><td>Unique URL-based identifier for the teaching subject</td><td>1</td></tr>

<tr><td>url-data</td><td>URI</td><td>Unique URL-based link to detailed information about the teaching subject</td><td>1</td></tr>

<tr><td>tittel</td><td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td><td>The title of the teaching subject</td><td>1..*</td></tr>

<tr><td>grep-type</td><td>URI</td><td>Specifies the type to be "opplaeringsfag"</td><td>1</td></tr>

<tr><td>status</td><td>URI</td><td>Indicates whether the teaching subject is "publisert" (published) or "utgått" (expired)</td><td>1</td></tr>

<tr><td>sist-endret</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Timestamp</a></td><td>Indicates when changes were last made to the data basis for the teaching subject</td><td>1</td></tr>

<tr><td>merkelapper</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td><td>
Reference(s) to objects (of type [[merkelapp|eng_type_merkelapp]]) that attach a semantic hook/tag to the teaching subject for marking and filtering purposes. See the list of possible <a href="https://data.udir.no/kl06/v201906/merkelapper">tags (merkelapper)</a>.</td><td>0..*</td></tr>

<tr><td>programomraader-referanse</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
<td>Reference to object(s) (of the grep-type [[programomraade|eng_type_programomraade]] (see the <a href="https://data.udir.no/kl06/v201906/programomraader">list</a>)) indicating which programme area(s) the teaching subject belongs to</td><td>0..*</td></tr>

<tr><td><a href="#laereplan-referanse">laereplan-referanse</a></td>
<td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
<td>Reference to object(s) linking the teaching subject to the competence aim sets of the curriculum, to indicate the target group of the education.</td><td>0..*</td></tr>

<tr>
    <td>fagkode-referanser</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Reference(s) to subject codes that apply to the teaching subject in the period given by the validity information in the object</td>
    <td>0..*</td>
</tr>

<tr>
    <td>fagomraade-referanser</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Reference(s) to [[subject areas|eng_type_fagomraade]] that the teaching subject is linked to</td>
    <td>0..*</td>
</tr>

<tr>
    <td>fortsetter-opplaering-i-samme-kompetansemaalsett-som</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Reference to other teaching subjects to indicate which one is the previous one within the same competence aim set.<br>
    NB: An array because it may be linked to teaching subjects with a different status (published/expired)</td>
    <td>0..*</td>
</tr>

<tr>
    <td>fagtype</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Reference object</a></td>
    <td>Reference to object (of the grep-type [[fagtype|eng_type_fagtype]]) indicating which type of subject this teaching subject belongs to.<br>Definition of fagtype:<br>"Grouping of subjects according to <a href="https://sokeresultat.udir.no/?query=udir-1"><i>Circular Udir-1-[a given year]</i></a>".<br>
(see also the <a href="https://data.udir.no/kl06/v201906/fagtyper">list of subject types</a>)</td>
    <td>1</td>
</tr>

<tr>
    <td>opplaeringsnivaa</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Reference object</a></td>
    <td>Reference to object (of the grep-type [[opplaeringsnivaa|eng_type_opplaeringsnivaa]]) indicating the level of education, either "Grunnskole" (primary and lower secondary school) or "Videregående opplæring" (upper secondary education and training).</td>
    <td>1</td>
</tr>

<tr>
    <td>tilleggsopplysninger</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Property to indicate additional administrative information</td>
    <td>0..*</td>
</tr>

<tr>
    <td>bygger-paa-fag</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Property for teaching subject to indicate which other teaching subject this builds on</td>
    <td>0..*</td>
</tr>

<tr>
    <td>for-aarstrinn</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Reference(s) to object(s) (of the grep-type [[aarstrinn|eng_type_aarstrinn]]) to indicate which year level(s) the teaching subject applies to</td>
    <td>0..*</td>
</tr>

<tr>
    <td>kortform</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">Array of language versioned text</a></td>
    <td>Short form of title</td>
    <td>0..*</td>
</tr>

<tr>
    <td>erstatter</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Indicates which teaching subject(s) this replaces</td>
    <td>0..*</td>
</tr>

<tr>
    <td>erstattes-av</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Indicates which teaching subject(s) this is replaced by</td>
    <td>0..*</td>
</tr>
</table>


<a name="laereplan-referanse"></a>
## 1.1 laereplan-referanse
###### Description
Reference to object(s) linking the teaching subject to the competence aim sets of the curriculum, to indicate the target group of the education.<br>
This property creates a bridge between administrative code lists (such as [[subject codes|eng_type_fagkode]] and the programme structure, <i>tilbudsstruktur</i>) and the content of the education (the curriculum sphere) for specific target groups (indicated in competence aim sets) and level/year (indicated in subject codes).

###### Properties, laereplan-referanse

<table>
<tr><th>Property</th><th>Type</th><th>Description</th><th>Multiplicity</th></tr>

<tr><td>tilhoerende-kompetansemaalsett</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td><td>Reference to object(s) (of the grep-type [[kompetansemaalsett|eng_type_kompetansemaalsett]] or [[kompetansemaalsett_lk20|eng_type_kompetansemaalsett_lk20]] (see the <a href="https://data.udir.no/kl06/v201906/kompetansemaalsett">list (LK06)</a> or <a href="https://data.udir.no/kl06/v201906/kompetansemaalsett-lk20">list (LK20)</a>)) indicating which competence aim set(s) the teaching subject belongs to.<br>
In this reference object, the associated validity object (with gyldig-fra and possibly gyldig-til) indicates the period the link is valid/current.</td><td>1..*</td></tr>

<tr><td>kode</td>
    <td>String</td>
    <td>Locally unique identifier for the curriculum reference</td>
    <td>1</td>
</tr>
<tr>
    <td>uri</td>
    <td>URI</td>
    <td>Unique URL-based identifier for the referenced curriculum</td>
    <td>1</td>
</tr>
<tr>
    <td>url-data</td>
    <td>URI</td>
    <td>Unique URL-based link to detailed information about the referenced curriculum</td>
    <td>1</td>
</tr>

<tr>
    <td>tittel</td>
    <td>String</td>
    <td>Title of the referenced curriculum in the default language</td>
    <td>1</td>
</tr>
<tr><td>gyldighet</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#26-gyldighet">Validity object</a></td>
    <td>Indicates the valid-from and valid-to dates for the reference to the curriculum.<br>
    NB: the validity periods may deviate from the validity information of some of the associated competence aim sets during a transition period in connection with introduction or phasing out.</td>
    <td>1</td>
</tr>
<tr><td>id</td>
    <td>UUID</td>
    <td>Globally unique identifier for the referenced curriculum</td>
    <td>1</td>
</tr>
<tr><td>grep-type</td>
    <td>URI</td>
    <td>Specifies the type to be "laereplan"</td>
    <td>1</td>
</tr>
<tr><td>status</td>
    <td>URI</td>
    <td>Indicates whether the referenced curriculum is "publisert" (published) or "utgått" (expired)</td>
    <td>1</td>
</tr>
</table>
