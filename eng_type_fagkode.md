> - This page is part of
>    - [[More in depth|engMer-i-dybden]]
>    - [[List of all types / classes in Grep|engListe-over-alle-typene-i-Grep]]
> - See also glossary lookup on [[fagkode]]<sup>@nob</sup>

<a name="fagkode"></a>
# 1. fagkode (subject-code<sup>@eng</sup>)
###### Description
identifier for a subject or part of a subject, used to specify training, examination, assessment and documentation <a href="https://data.udir.no/kl06/v201906/fagkoder">See list of instances of subject codes</a>.

**Note:** Example: MAT0011 "Mathematics 10th year level, oral".

###### Example
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/fagkoder/NOR1260
```
The response (abbreviated, "…" marks omitted content):
```json
{
  "kode": "NOR1260",
  "uri": "http://psi.udir.no/kl06/NOR1260",
  "url-data": "https://data.udir.no/kl06/v201906/fagkoder/NOR1260",
  "tittel": [
    {
      "spraak": "default",
      "verdi": "Norsk, vg1 studieforberedende utdanningsprogram, skriftlig"
    },
    "…"
  ],
  "grep-type": "http://psi.udir.no/ontologi/kl06/fagkode",
  "status": "https://data.udir.no/kl06/v201906/status/status_publisert",
  "fagtype": {
    "kode": "fagtype_fellesfag",
    "url-data": "https://data.udir.no/kl06/v201906/fagtyper/fagtype_fellesfag",
    "tittel": "Fellesfag"
  },
  "opplaeringsnivaa": {
    "kode": "opplaeringsnivaa_videregaaende",
    "url-data": "https://data.udir.no/kl06/v201906/opplaeringsnivaa/opplaeringsnivaa_videregaaende",
    "tittel": "Videregående opplæring"
  },
  "opplaeringsfag": [
    {
      "kode": "NOR1Z63",
      "url-data": "https://data.udir.no/kl06/v201906/opplaeringsfag/NOR1Z63",
      "tittel": "Norsk vg1 studieforberedende utdanningsprogram"
    }
  ],
  "vurderingsordning": [
    {
      "trekkordning": {
        "kode": "trekkordning_1",
        "url-data": "https://data.udir.no/kl06/v201906/trekkordninger/trekkordning_1",
        "tittel": "Ingen eksamen"
      },
      "type-eksamensordning": {
        "kode": "eksamensordning_1",
        "url-data": "https://data.udir.no/kl06/v201906/eksamensordninger/eksamensordning_1",
        "tittel": "Ingen eksamen"
      },
      "vurderingsuttrykk": {
        "kode": "vurderingsuttrykk_tall",
        "url-data": "https://data.udir.no/kl06/v201906/vurderingsuttrykk/vurderingsuttrykk_tall",
        "tittel": "Tall"
      },
      "elevtype": "http://psi.udir.no/ontologi/eksamen_vurdering_elev",
      "standpunktvurdering": false
    },
    "…"
  ]
}
```

###### In SPARQL
The grep-type is `u:fagkode` (`http://psi.udir.no/ontologi/kl06/fagkode`). Current subject codes of the subject type fellesfag (common core subject):
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?kode ?tittel WHERE {
  ?fk a u:fagkode ;
      u:kode ?kode ;
      u:tittel ?tittel ;
      u:fagtype <http://psi.udir.no/kl06/fagtype_fellesfag> ;
      u:status <https://data.udir.no/kl06/v201906/status/status_publisert> .
  FILTER(lang(?tittel) = "default")
} ORDER BY ?kode
```
See [Grep's SPARQL service](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste) (in Norwegian) for how to run the query.

###### Properties, fagkode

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
    <td>Globally unique identifier for the subject code</td>
    <td>1</td>
</tr>
<tr>
    <td>kode (code<sup>@eng</sup>)</td>
    <td>String</td>
    <td>Locally unique identifier for the subject code</td>
    <td>1</td>
</tr>
<tr>
    <td>url-data</td>
    <td>URI</td>
    <td>Globally unique URL-based link to detailed information about the subject code</td>
    <td>1</td>
</tr>
<tr>
    <td>tittel (title<sup>@eng</sup>)</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a><sup>@nob</sup></td>
    <td>Title of the subject code</td>
    <td>1..*</td>
</tr>
<tr>
    <td>grep-type</td>
    <td>URI</td>
    <td>Specifies the type to be "fagkode" (subject-code<sup>@eng</sup>)</td>
    <td>1</td>
</tr>

<tr>
    <td>status</td>
    <td>URI</td>
    <td>Indicates whether the subject code is "publisert" (published<sup>@eng</sup>) or "utgått" ("expired"<sup>@eng</sup>)</td>
    <td>1</td>
</tr>
<tr>
    <td>merkelapper (tags<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a>(tags<sup>@nob</sup>)</td><td>
Reference(s) to objects (of type [[merkelapp|eng_type_merkelapp]]) that associate the subject code with a semantic hook/tag for marking and filtering purposes. See list of possible <a href="https://data.udir.no/kl06/v201906/merkelapper">merkelapper</a>.</td><td>0..*</td>
</tr>

<tr>
    <td><a href="#vurderingsordning">vurderingsordning</a> (examination-and-assessment<sup>@eng</sup>)</td>
    <td>Array</td>
    <td>Array of objects (for pupil and external candidate, respectively) that collect information about the examination and assessment scheme.</td>
    <td>0..*</td>
</tr>

<tr>
    <td>opplaeringsfag (teaching-subject<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Reference to objects (of the grep-type [[opplaeringsfag|eng_type_opplaeringsfag]]) which indicates what a group of pupils / apprentices / private candidates should be taught (acts as a bridge between subject code and curriculum in the data model)</td>
    <td>0..*</td>
</tr>

<tr>
    <td>benyttes-sammen-med (used-together-with<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Subject code property to specify other subject codes it belongs to (in the same training subject)</td>
    <td>0..*</td>
</tr>

<tr>
    <td>erstatter (replaces<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Indicates which subject code(s) this replaces</td>
    <td>0..*</td></tr>

<tr>
    <td>erstattes-av (replaced-by<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Indicates which subject code(s) this is replaced by</td>
    <td>0..*</td>
</tr>

<tr>
    <td>omfang-totalt (extent-total<sup>@eng</sup>)</td>
    <td>Int</td>
    <td>Attribute for "fagkode" (subject code) to specify how many hours (units of 60 minutes) it is allocated for one school year.</td>
    <td>0..1</td>
</tr>

<tr>
    <td>omfang-vitnemaal (extent-diploma<sup>@eng</sup>)</td>
    <td>Int</td>
    <td>Attribute for "fagkode" (subject code) to specify how many hours (units of 60 minutes) which is applied to the diploma.</td>
    <td>0..1</td>
</tr>

<tr>
    <td>&#128721  <i>omfang-til-naa (extent-until-now<sup>@eng</sup>)</i></td>
    <td><i>Int</i></td>
    <td><i>Property that is no longer in use, but exists for some previous subject codes. This was used to indicate how many hours (60 min. units) the pupil has so far completed in an interrupted multi-year subject. Today, subject codes apply for one year step at a time, and we instead use "omfang-totalt" (extent-total<sup>@eng</sup>) and "omfang-vitnemaal" (extent-diploma<sup>@eng</sup>) to express the same.</i></td>
    <td><i>0..1</i></td>
</tr>

<tr>
    <td><a href="#naar-kan-man-ta-eksamen">naar-kan-man-ta-eksamen</a> (when-can-you-have-exams<sup>@eng</sup>)</td>
    <td>Object</td><td>Attribute for subject code to indicate the possibly first and last semester exam may occur</td>
    <td>0..1</td>
</tr>

<tr>
    <td><a href="#naar-gis-det-undervisning">naar-gis-det-undervisning</a> (when-the-teaching-is-or-was-administered<sup>@eng</sup>)</td>
    <td>Object</td>
    <td>Subject code property to indicate the possibly first and last semester teaching can be administered</td>
    <td>0..1</td>
    </tr>

<tr>
    <td><a href="#sensur">sensur</a> (grading-arrangement<sup>@eng</sup>)</td>
    <td>Object</td>
    <td>"fagkode" (subject code<sup>@eng</sup>) property to indicate whether the grading is administered centrally or locally</td>
    <td>0..1</td>
</tr>

<tr>
    <td><a href="#oppgave">oppgave</a> (examination-task<sup>@eng</sup>)</td>
    <td>Object</td>
    <td>"fagkode" (subject code<sup>@eng</sup>) property to specify whether the exam is centrally provided, or locally provided.</td>
    <td>0..1</td>
</tr>

<tr>
    <td>tilleggsopplysninger (comments-and-annotations<sup>@eng</sup>)</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>"fagkode" (subject-code<sup>@eng</sup>) property to set administrative additional information.</td>
    <td>0..1</td>
</tr>

<tr>
    <td>bygger-paa-fag (subject-code-based-on<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Property for specifying which subject code(s) this subject code is based on</td>
    <td>0..*</td>
</tr>

<tr>
    <td>gyldig-fra (valid-from<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Timestamp</a></td>
    <td>Subject code property to indicate from which date it is valid</td>
    <td>0..1</td>
</tr>

<tr>
    <td>gyldig-til (valid-until<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Timestamp</a></td>
    <td>Subject code property to indicate until which date it is valid</td>
    <td>0..1</td>
</tr>

<tr>
    <td>iso-639-2-kode (iso-639-2-code<sup>@eng</sup>)</td><td>URI</td>
    <td>subject code property for "language subjects" to indicate which language the subject is about according to the syntax http://psi.oasis-open.org/iso/639#[code]</td>
    <td>0..1</td>
</tr>

<tr>
    <td>fagtype (subject-type<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Reference to objects (of the Grep type [[fagtype|eng_type_fagtype]]) which indicates which type(s) of subject(s) this subject code belongs to. <br> Definition of subject type:<br>"Grouping of subjects according to <a href =" https://sokeresultat.udir.no/?query=udir-1"> <i> Circular Udir-1-[a given year]</a></i>".<br>(See also <a href="https://data.udir.no/kl06/v201906/fagtyper">array of subject types</a>)</td>
    <td>0..*</td>
</tr>

<tr>
    <td>opplaeringsnivaa (teaching-level<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Reference(s) to objects (of the Grep type [[opplaeringsnivaa|eng_type_opplaeringsnivaa]]) which indicates which teaching-level(s) the subject code applies to.<br>(See also <a href="https://data.udir.no/kl06/v201906/opplaeringsnivaa">array of teaching-levels</a>)</td>
    <td>0..*</td>
</tr>

<tr>
    <td>kortform (short-form<sup>@eng</sup>)</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>Short form of "tittel" (title<sup>@eng</sup>)</td>
    <td>0..*</td>
</tr>
<tr>
    <td>sist-endret (last-modified<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Timestamp</a><sup>@nob</sup></td>
    <td>Indicates when changes were last made to the data basis for the subject code</td>
    <td>1</td>
</tr>

<tr>
    <td>spraaknivaa</td>
    <td>Object</td>
    <td>Property for subject codes that are language subjects, indicating the level according to the CEFR framework. Object of grep-type [[spraaknivaa|eng_type_spraaknivaa]]. The value is <code>null</code> for subject codes that are not language subjects</td>
    <td>0..1</td>
</tr>
<tr>
    <td>tilleggseksamen-ikke-normalt-loep</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Property for subject code to indicate additional exam(s) for those who have not followed the normal educational path (see [[GREPF-1939]]). Each reference is to another subject code. Empty array if the subject code is not linked to any additional exam</td>
    <td>0..*</td>
</tr>
<tr>
    <td>uri</td>
    <td>URI</td>
    <td>Unique URL-based identifier for the subject code</td>
    <td>1</td>
</tr>
</table>

<a name="vurderingsordning"></a>
## 1.1. vurderingsordning (examination-and-assessment<sup>@eng</sup>)

###### Description
Describes assessment for pupils and/or private candidates.<br>
The array consists of a maximum of two instances of examination and assessment schemes, one for each of the "pupil types" <code>elevtype_elev</code> (pupil) and <code>elevtype_privatist</code> (private candidate).
###### Worth noting about pupil types
We only have two target groups / candidate types today; pupil and private candidate. For subject codes that have training in training establishments, the pupil must be interpreted as an "apprentice" and a private candidate as a "practice candidate or others who do not follow the normal course". In addition, pupils in subject codes for school-based education and training for adults (subject codes with the tag "for_voksenopplaering") must be interpreted as "participant".

###### Properties, vurderingsordning
<table>
<tr>
    <th>Property</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>
<tr>
    <td>elevtype (pupil-type<sup>@eng</sup>)</td>
    <td>URI</td>
    <td>Specifies the target audience for the examination-and-assessment, either "http://psi.udir.no/ontologi/eksamen_vurdering_elev" or "http://psi.udir.no/ontologi/eksamen_vurdering_privatist" (i.e. pupil or private candidate)</td>
    <td>1</td>
</tr>
<tr>
    <td>trekkordning (draw-arrangement<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Reference object</a></td><td>Reference to object (Grep-type 'trekkordning' (draw-arrangement<sup>@eng</sup>) (see <a href="https://data.udir.no/kl06/v201906/trekkordninger">list of occurrences</a>)) which indicates which draw arrangement applies to the subject code for the given target group (pupil / private candidate), according to the Education Regulations (opplæringsforskrifta) § 9-28 (<a href="https://www.udir.no/regelverkstolkninger/opplaring/forskrift-om-grunnskoleopplaringa-og-den-vidaregaande-opplaringa-opplaringsforskrifta/tredje-delen--fellesreglar-for-grunnskoleopplaringa-og-den-vidaregaande-opplaringa-for-barn-og-unge/kapittel-9-individuell-vurdering/v.-eksamen/-9-28-eksamensformer-tidsramme-og-trekk-av-elevar-til-eksamen">examination forms, time frames and draw of pupils for examination, with Udir's interpretation</a>).</td><td>0..1</td></tr>

<tr>
    <td>type-eksamensordning (type-of-examination-arrangement<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Reference object</a></td>
    <td>Reference to object (the Grep-type eksamensordning (examination arrangement) (see <a href="https://data.udir.no/kl06/v201906/eksamensordninger">list of instances</a>)) which indicates the type of examination arrangement that applies to the target group specified in the examination and assessment scheme</td>
    <td>0..1</td>
</tr>

<tr>
    <td>vurderingsuttrykk (expression-of-assessment<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Reference object</a></td>
    <td>Reference to object of the Grep-type 'vurderingsuttrykk' (expression-of-assessment<sup>@eng</sup>) (see <a href="https://data.udir.no/kl06/v201906/vurderingsuttrykk">list of instances</a>)) to be entered for the target group specified in the examination-form,  whether it should be given numerical grades or whether to use other expressions of assessment.</td>
    <td>0..1</td>
</tr>

<tr>
    <td>eksamensform-paa-vitnemaalet (examination-form-to-certificate<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Reference object</a></td>
    <td>Reference to object (of the Grep-type eksamensform (examination form) (see <a href="https://data.udir.no/kl06/v201906/eksamensformer">list of instances</a>)) which indicates the form of examination to be entered on the diploma for the target group specified in the examination and assessment scheme.</td>
    <td>0..1</td>
</tr>

<tr><td>standpunktvurdering (overall-achievement-assessment<sup>@eng</sup>)</td><td>Boolean</td><td>Boolean value if the examination and assessment scheme is to contain overall achievement assessment.</td><td>1</td></tr>

<tr><td>halvaarsvurdering-2-benyttes-ved-inntak-til-hoeyere-trinn-VIGO<br>(half-year-assessment-2-used-for-admission-to-higher-level-in-upper-secondary-school-vigo<sup>@eng</sup>)</td><td>Boolean</td><td>Property for an examination and assessment scheme without overall achievement grades to indicate whether mid-year assessment is used for admission to higher education in upper secondary school (<a href="http://vigo.no">vigo.no</a>).</td><td>1</td></tr>

<tr><td><a name="hoeyeste-nivaa (highest-level<sup>@eng</sup>)"></a>hoeyeste-nivaa</td><td>Boolean</td><td>Property for the examination and assessment to indicate whether it represents the highest level.</td><td>1</td></tr>
</table>

<a name="naar-kan-man-ta-eksamen"></a>
## 1.2. naar-kan-man-ta-eksamen (when-can-you-have-exams<sup>@eng</sup>)

###### Description
Property for subject code to indicate the first and possibly last semester in which an exam can be taken.<br>
In our RDF / SPARQL service, the objects below are flattened / merged as follows:
- <a href="http://psi.udir.no/ontologi/kl06/naar-kan-man-ta-eksamen-foerste-semester">naar-kan-man-ta-eksamen-foerste-semester</a> with value, e.g. <a href="http://psi.udir.no/kl06/semester_hoest_2008">semester_hoest_2008</a>
- <a href="http://psi.udir.no/ontologi/kl06/naar-kan-man-ta-eksamen-siste-semester">naar-kan-man-ta-eksamen-siste-semester</a> with value, e.g. <a href="http://psi.udir.no/kl06/semester_hoest_2008">semester_hoest_2008</a>

###### Properties, naar-kan-man-ta-eksamen
<table>
<tr>
    <th>Property</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>
<tr>
    <td><a href="#naar-kan-man-ta-eksamen-foerste-semester">foerste-semester (first-semester<sup>@eng</sup>)</a></td>
    <td>Reference to object</td>
    <td>Reference and description of the first semester the exam can be taken.</td>
    <td>0..1</td>
</tr>

<tr>
    <td><a href="#naar-kan-man-ta-eksamen-siste-semester">siste-semester</a></td>
    <td>Reference to object</td>
    <td>Reference and description of the last semester the exam can be taken.</td>
    <td>0..1</td>
</tr>
</table>





<a name="naar-kan-man-ta-eksamen-foerste-semester"></a>
### 1.2.1 foerste-semester (first-semester<sup>@eng</sup>)
###### Description
Property for subject code to indicate the first semester in which an exam can be taken.
###### Properties, foerste-semester
<table>
<tr>
    <th>Property</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>
<tr>
    <td>beskrivelse (description<sup>@eng</sup>)</a>
    </td><td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>Example: "Vår 2008" ("Spring 2008"<sup>@eng</sup>)</td>
    <td>1</td>
</tr>

<tr>
    <td>uri</a></td>
    <td>URI</td>
    <td>Globally unique, URL-based identifier for the current semester</td>
    <td>1</td>
</tr>

<tr>
    <td>grep-type</a></td>
    <td>URI</td>
    <td>Specifies the type of the current semester to be of the Grep type "[[semester|eng_type_semester]]" (see <a href="https://data.udir.no/kl06/v201906/semester">list of instances</a>)</td>
    <td>1</td></tr>
</table>













<a name="naar-kan-man-ta-eksamen-siste-semester"></a>
### 1.2.2 siste-semester (last-semester<sup>@eng</sup>)
###### Description
Property for subject code to indicate the last semester in which an exam can be taken.
###### Properties, siste-semester
<table>
<tr>
    <th>Property</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>
<tr>
    <td>beskrivelse (description<sup>@eng</sup>)</a>
    </td><td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>Example: "Høst 2008" ("Autumn 2008"<sup>@eng</sup>)</td>
    <td>1</td>
</tr>

<tr>
    <td>uri</a></td>
    <td>URI</td>
    <td>Globally unique, URL-based identifier for the current semester</td>
    <td>1</td>
</tr>

<tr>
    <td>grep-type</a></td>
    <td>URI</td>
    <td>Specifies the type of the current semester to be of the Grep type "[[semester|eng_type_semester]]" (see <a href="https://data.udir.no/kl06/v201906/semester">list of instances</a>)</td>
    <td>1</td></tr>
</table>






<a name="naar-gis-det-undervisning"></a>
## 1.3. naar-gis-det-undervisning (when-the-teaching-is-or-was-administered<sup>@eng</sup>)

###### Description 
Property for subject code to indicate the first and possibly last semester in which teaching can be given.<br>
In our RDF / SPARQL service, the objects below are flattened / merged as follows:
- <a href="http://psi.udir.no/ontologi/kl06/naar-gis-det-undervisning-foerste-semester">naar-gis-det-undervisning-foerste-semester</a> with value, e.g. <a href="http://psi.udir.no/kl06/semester_hoest_2008">semester_hoest_2008</a>
- <a href="http://psi.udir.no/ontologi/kl06/naar-gis-det-undervisning-siste-semester">naar-gis-det-undervisning-siste-semester</a> with value, e.g. <a href="http://psi.udir.no/kl06/semester_hoest_2008">semester_hoest_2008</a>

###### Properties, naar-gis-det-undervisning
<table>
<tr>
    <th>Property</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>

<tr>
    <td><a href="#naar-gis-det-undervisning-foerste-semester">foerste-semester</a> (when-the-teaching-is-or-was-administered-first-semester<sup>@eng</sup>)</td>
    <td>Reference to object</td>
    <td>Property for "fagkode" (subject code<sup>@eng</sup>) to refer to and describe the first possible term it can be taught.</td>
    <td>0..1</td>
</tr>

<tr>
    <td><a href="#naar-gis-det-undervisning-siste-semester">siste-semester</a> (when-the-teaching-is-or-was-administered-last-semester<sup>@eng</sup>)</td>
    <td>Reference to object</td>
    <td>Property for "fagkode" (subject code<sup>@eng</sup>) to refer to and describe the last possible term it can be taught.</td>
    <td>0..1</td>
</tr>
</table>

<a name="naar-gis-det-undervisning-foerste-semester"></a>
### 1.3.1 foerste-semester (first-semester<sup>@eng</sup>)
###### Description
Property for "fagkode" (subject code<sup>@eng</sup>) to refer to and describe the first possible semester it can be taught.
###### Properties, foerste-semester
<table>
<tr>
    <th>Property</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>
<tr>
    <td>beskrivelse (description<sup>@eng</sup>)</a></td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>Example: "Høst 2008" ("Autumn 2008"<sup>@eng</sup>)</td>
    <td>1</td>
</tr>
<tr>
    <td>uri</a>
    </td><td>URI</td>
    <td>Globally unique URL-based identifier for the current semester</td>
    <td>1</td>
</tr>
<tr>
    <td>grep-type</a></td>
    <td>URI</td>
    <td>Specifies the type of the current semester to be of the Grep type "[[semester|eng_type_semester]]" (see <a href="https://data.udir.no/kl06/v201906/semester">list of instances</a>)</td>
    <td>1</td>
</tr>
</table>


<a name="naar-gis-det-undervisning-siste-semester"></a>
### 1.3.2 siste-semester (last-semester<sup>@eng</sup>)
###### Description
Property for "fagkode" (subject code<sup>@eng</sup>) to refer to and describe the last possible semester it can be taught.
###### Properties, siste-semester
<table>
<tr>
    <th>Property</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>
<tr>
    <td>beskrivelse (description<sup>@eng</sup>)</a></td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>Example: "Vår 2008" ("Spring 2008"<sup>@eng</sup>)</td>
    <td>1</td>
</tr>
<tr>
    <td>uri</a>
    </td><td>URI</td>
    <td>Globally unique URL-based identifier for the current semester</td>
    <td>1</td>
</tr>
<tr>
    <td>grep-type</a></td>
    <td>URI</td>
    <td>Specifies the type of the current semester to be of the Grep type "[[semester|eng_type_semester]]" (see <a href="https://data.udir.no/kl06/v201906/semester">list of instances</a>)</td>
    <td>1</td>
</tr>
</table>



<a name="sensur"></a>
## 1.4 sensur (grading-arrangement<sup>@eng</sup>)
###### Description
"fagkode" (subject code<sup>@eng</sup>) property to indicate whether the grading is administered centrally or locally
###### Properties, sensur
<table>
<tr>
    <th>Property</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>
<tr>
    <td>beskrivelse</a></td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>Example: "Lokal" ("Locally"<sup>@eng</sup>) or "Sentral" ("Central"<sup>@eng</sup>)</td>
    <td>1</td>
</tr>

<tr>
    <td>uri</a></td>
    <td>URI</td>
    <td>Globally unique URL-based identifier for current grading arrangement.<br>Either "http://psi.udir.no/kl06/sensur_lokal" or "http://psi.udir.no/kl06/sensur_sentral"</td>
    <td>1</td>
</tr>
<tr>
    <td>grep-type</a></td>
    <td>URI</td>
    <td>Specifies the type of the current grading arrangement to be of the Grep type "[[sensur|eng_type_sensur]]" (no array in the API)</td>
    <td>1</td>
</tr>
</table>

<a name="oppgave"></a>
## 1.5 oppgave (examination-task<sup>@eng</sup>)
###### Description
Property for "fagkode" (subject code<sup>@eng</sup>) to specify whether the exam is centrally provided, or locally provided.
###### Properties, oppgave
<table>
<tr>
    <th>Property</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>
<tr>
    <td>beskrivelse (description<sup>@eng</sup>)</a></td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>Example: "Lokal" ("Locally"<sup>@eng</sup>) or "Sentral" ("Central"<sup>@eng</sup>)</td>
    <td>1</td>
</tr>
<tr>
    <td>uri</a>
    </td><td>URI</td>
    <td>Globally unique URL-based identifier for current examination-task<br>either "http://psi.udir.no/kl06/oppgave_lokal" or "http://psi.udir.no/kl06/oppgave_sentral"</td>
    <td>1</td>
</tr>
<tr>
    <td>grep-type</a></td>
    <td>URI</td>
    <td>Specifies the type of the current examination-task to be of the Grep type "[[oppgave|eng_type_oppgave]]" (no array in the API)</td>
    <td>1</td>
</tr>
</table>
