> - This page is part of
>    - [[More in depth|engMer-i-dybden]]
>    - [[List of all types / classes in Grep|engListe-over-alle-typene-i-Grep]]
> - Norwegian version: [[laereplan_lk20|type_laereplan_lk20]]
> - See also glossary lookup on [[læreplan]]<sup>@nob</sup>

<a name="laereplan_lk20"></a>
# Curriculum (LK20), properties and associated types (and their properties)

Instances of this grep-type: see the <a href="https://data.udir.no/kl06/v201906/laereplaner-lk20">json array</a>.

See also: [laereplan](eng_type_laereplan) (LK06)


## Table of contents
1. [Models](#modeller)
	* 1.1. [Curriculum (LK20)](#laereplan_lk20)
		* 1.1.1. [About the subject](#lpomfagetkapittel)
		* 1.1.2. [Competence aims](#lpkompetansemaalkapittel)
		* 1.1.3. [Assessment](#lpvurderingkapittel)
	* 1.2. [Core element](#kjerneelement)
	* 1.3. [Interdisciplinary topic](#tverrfagligtema)
	* 1.4. [Basic skill](#grunnleggendeferdighet)
	* 1.5. [Set of competence aims](#kompetansemaalsett)
	* 1.6. [Competence aim](#kompetansemaal)
	* 1.7. [Verb](#verb)
2. [Special data types, common classes and rules](#spesielledatatyperogregler)
	* 2.1. [Language codes](#spraakkoder)
	* 2.2. [Timestamp](#tidsstempel)
	* 2.3. [Language versioned text](#spraakversjonerttekst)
	* 2.4. [Regulatory text](#forskriftstekst)
	* 2.5. [Reference](#referanse)
	* 2.6. [Validity](#gyldighet)


<a name="modeller"></a>
## 1. Models
**laereplan_lk20 (curriculum_lk20<sup>@eng</sup>)**<br>
Curriculum (both LK06 and LK20) is one of the most central elements in Grep. Below we have tried to illustrate this with a graph showing the Grep-type  curriculum (LK20) in the context of associated types (core elements, basic skills, competence aim set, competence aims and verbs), but also how the curriculum part of Grep is connected to the administrative part of Grep via competence aim set and teaching subjects (which is the way to find, for example, the associated subject codes, the programme structure (tilbudsstruktur), etc.).<br>
![Illustration: Grep as graphs (simplified)](https://raw.githubusercontent.com/wiki/Utdanningsdirektoratet/KL06-LK20-public/bilder/grep-som-grafer-lk20-eng.png)<br>
Note that the competence aims in laereplan_lk20 are directly below the competence aim sets, in contrast to what in laereplan (LK06) was called the main areas. See the LK06 model below for comparison. In LK20, the competence aims are sorted directly under the competence aim set. In addition, there are references to the three types of elements under "about the subject"; core elements, interdisciplinary topics and basic skills. Note that a competence aim can be connected to anything from none to one or more of these three types at a time. For example, one competence aim can be linked to two core elements, no interdisciplinary topics and all basic skills.

**curriculum (LK06)** (in comparison)<br>
The model for the curriculum (LK06) was quite different, and is described in simplified terms in the illustration below. Note in particular that these have an extra level, "HO" (main area) which functioned as a container for the competence aims in a given curriculum, while in laereplan_lk20 the competence aims are directly under the competence aim set.<br>
![Illustration: Curriculum LK06 and other Grep as graphs (simplified)](https://raw.githubusercontent.com/wiki/Utdanningsdirektoratet/KL06-LK20-public/bilder/LK06-graf_eng.png)<br>
<a name="laereplan_lk20"></a>
### 1.1. Curriculum (LK20)

###### Description
digital representation in Grep of a curriculum according to the Knowledge Promotion (LK20)

**Note:** Technical edition in Grep of the superordinate concept [[udir:Laereplan|eng_udir_Laereplan]]. See [[Superordinate concepts in the Udir namespace|engOverbegrep-under-Udir-navnerommet]] for what the superordinate concepts are. LK20 is also called the curriculum renewal (fagfornyelsen).

Curricula for subjects contain three main parts:

* <a href="#lpomfagetkapittel">about the subject</a>
* <a href="#lpkompetansemaalkapittel">competence aims</a>
* <a href="#lpvurderingkapittel">assessment</a>

###### Example
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/laereplaner-lk20/NOR01-08
```
The response (abbreviated, "…" marks omitted content):
```json
{
  "kode": "NOR01-08",
  "uri": "http://psi.udir.no/kl06/NOR01-08",
  "url-data": "https://data.udir.no/kl06/v201906/laereplaner-lk20/NOR01-08",
  "tittel": {
    "tekst": [
      {
        "spraak": "default",
        "verdi": "Læreplan i norsk"
      },
      "…"
    ],
    "forskrift": true
  },
  "grep-type": "http://psi.udir.no/ontologi/kl06/laereplan_lk20",
  "status": "https://data.udir.no/kl06/v201906/status/status_publisert",
  "laereplanstruktur": {
    "kode": "laereplanstruktur_1",
    "url-data": "https://data.udir.no/kl06/v201906/laereplanstruktur/laereplanstruktur_1",
    "tittel": "Vanlig"
  },
  "fastsettelsesinformasjon": {
    "fastsatt-spraak": {
      "kode": "nob",
      "url-data": "https://data.udir.no/kl06/v201906/spraak/nob",
      "tittel": "Bokmål"
    },
    …
  },
  "tilgjengelige-spraak": [
    {
      "kode": "eng",
      "url-data": "https://data.udir.no/kl06/v201906/spraak/eng",
      "tittel": "Engelsk"
    },
    "… 3 in total"
  ],
  "erstatter": [
    {
      "kode": "NOR01-07",
      "url-data": "https://data.udir.no/kl06/v201906/laereplaner-lk20/NOR01-07",
      "tittel": "Læreplan i norsk"
    }
  ],
  "kompetansemaal-kapittel": {
    "kompetansemaalsett": [
      {
        "kode": "KV1107",
        "url-data": "https://data.udir.no/kl06/v201906/kompetansemaalsett-lk20/KV1107",
        "tittel": "Kompetansemål og vurdering 2. trinn"
      },
      "… 9 in total"
    ],
    …
  }
}
```

###### In SPARQL
The grep-type is `u:laereplan_lk20` (`http://psi.udir.no/ontologi/kl06/laereplan_lk20`). Current LK20 curricula with title:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?kode ?tittel WHERE {
  ?lp a u:laereplan_lk20 ;
      u:kode ?kode ;
      u:tittel ?tittel ;
      u:status <https://data.udir.no/kl06/v201906/status/status_publisert> .
  FILTER(lang(?tittel) = "default")
} ORDER BY ?kode
```
See [Grep's SPARQL service](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste) (in Norwegian) for how to run the query.

###### Properties, laereplan_lk20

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
    <td>Globally unique identifier for the curriculum</td>
    <td>1</td>
</tr>
<tr>
    <td>kode (code<sup>@eng</sup>)</td>
    <td>String</td>
    <td>Locally unique identifier for the curriculum</td>
    <td>1</td>
</tr>
<tr>
    <td>uri</td>
    <td>URI</td>
    <td>Unique URL-based identifier for the curriculum</td>
    <td>1</td>
</tr>
<tr>
    <td>url-data</td>
    <td>URI</td>
    <td>Unique URL-based link to detailed information about the curriculum</td>
    <td>1</td>
</tr>
<tr>
    <td>tittel (title<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">Regulatory text (Forskriftstekst)</a></td>
    <td>Title of the curriculum</td>
    <td>1</td>
</tr>
<tr>
    <td>kortform (short-form<sup>@eng</sup>)</td>
    <td>Array</td>
    <td>Array of short forms of the title of the curriculum</td>
    <td>1..*</td>
</tr>
<tr>
    <td>grep-type</td>
    <td>URI</td>
    <td>Specifies the type to be the renewed curriculum (LK20 and LK20S)</td>
    <td>1</td>
</tr>
<tr>
    <td>status</td>
    <td>URI</td>
    <td>Indicates whether the curriculum is "publisert" (published) or "utgått" (expired)</td>
    <td>1</td>
</tr>
<tr>
    <td>sist-endret (last-modified<sup>@eng</sup>)</td>
    <td><a href="#tidsstempel">Timestamp</a></td>
    <td>Indicates when changes were last made to the data basis for the curriculum</td>
    <td>1</td>
</tr>
<tr>
    <td>fastsettelsesinformasjon (determination-information<sup>@eng</sup>)</td>
    <td>Object</td>
    <td>The determination information includes the time the curriculum was adopted, language versioned text that describes who adopted it, and the language the curriculum was adopted in.</td>
    <td>1</td>
</tr>
<tr>
    <td>fagtype (subject-type<sup>@eng</sup>)</td>
    <td>Array</td>
    <td>Indicates which <a href="https://data.udir.no/kl06/v201906/fagtyper">subject type(s)</a> the curriculum is. For curricula for continuous subjects (both primary and secondary school), two subject types are given: fagtype_grunnskolefag and fagtype_fellesfag.</td>
    <td>1..*</td>
</tr>
<tr>
    <td>tilgjengelige-spraak (available-languages<sup>@eng</sup>)</td>
    <td>Array</td>
    <td>Reference(s) to object(s) (of type [[spraak|eng_type_spraak]]) indicating which languages the curriculum is available in.</td>
    <td>1..*</td>
</tr>
<tr>
    <td>opplaeringsnivaa (teaching-levels<sup>@eng</sup>)</td>
    <td>Array</td>
    <td>Array of <a href="https://data.udir.no/kl06/v201906/opplaeringsnivaa">teaching levels</a> the curriculum applies to. For curricula for continuous subjects (both primary and secondary school), two teaching levels are given: opplaeringsnivaa_grunnskole and opplaeringsnivaa_videregaaende.</td>
    <td>1..*</td>
</tr>
<tr>
    <td>ordforklaringer (word explanations<sup>@eng</sup>)</td>
    <td>Array</td>
    <td>Array of associated word explanations.</td>
    <td>0..*</td>
</tr>
<tr>
    <td>gyldighetsperiode (validity-period<sup>@eng</sup>)</td>
    <td>Object</td>
    <td>Object with language versioned values for the headings "gjelder fra" (valid from) and "gjelder til" (valid until) and with the date (timestamp) for each.</td>
    <td>1</td>
</tr>
<tr>
    <td>erstatter (replaces<sup>@eng</sup>)</td>
    <td>Array</td>
    <td>Reference to the curriculum(s) this replaces.</td>
    <td>0..*</td>
</tr>
<tr>
    <td>erstattes-av (replaced-by<sup>@eng</sup>)</td>
    <td>Array</td>
    <td>Reference to the curriculum(s) that replace this one.</td>
    <td>0..*</td>
</tr>
<tr>
    <td>laereplanstruktur</td>
    <td>Object</td>
    <td>Reference to object (of type [[laereplanstruktur|eng_type_laereplanstruktur]]) indicating whether the curriculum is "regular" (laereplanstruktur_1, structured by year level/subject) or "module-structured" (laereplanstruktur_2, structured by specified modules). All LK20 curricula have a value (see [[GREPF-2141]] and [[Modulstrukturerte læreplaner]])</td>
    <td>1</td>
</tr>
<tr>
    <td>opprinnelige-planer</td>
    <td>Array</td>
    <td>Reference to curriculum/curricula (of type [[laereplan_lk20|eng_type_laereplan_lk20]]) that a module-structured curriculum is made from, i.e. where competence aims were taken from (see the property "hentet-fra" on [[kompetansemaal_lk20|eng_type_kompetansemaal_lk20]]). Empty array for curricula that are not module-structured (see [[GREPF‐2096]])</td>
    <td>0..*</td>
</tr>
<tr>
    <td>siste-eksamen (last-examination<sup>@eng</sup>)</td>
    <td><a href="#tidsstempel">Timestamp</a></td>
    <td>Property for curriculum to indicate the last possible date an examination can be taken.</td>
    <td>0..1</td>
</tr>
<tr>
    <td>merkelapper (tags<sup>@eng</sup>)</td>
    <td>Array</td>
    <td>Array of references to tags.</td>
    <td>0..*</td>
</tr>
<tr>
    <td><a href="#lpomfagetkapittel">om-faget-kapittel</a></td>
    <td>Object</td>
    <td>Short descriptions of the subject's relevance, the subject's core elements, and short subject-specific texts on values and principles in the core curriculum, interdisciplinary topics and basic skills.</td>
    <td>1</td>
</tr>
<tr>
    <td><a href="#lpkompetansemaalkapittel">kompetansemaal-kapittel (competence-aim-chapter<sup>@eng</sup>)</a></td>
    <td>Object</td>
    <td>The competence aims in the subject describe what the pupil or apprentice is to master after completing training at specific year levels.</td>
    <td>1</td>
</tr>
<tr>
    <td><a href="#lpvurderingkapittel">vurderingsordning-kapittel (assessment-chapter<sup>@eng</sup>)</a></td>
    <td>Object</td>
    <td>The final assessment includes steps for overall achievement assessment, expressions of assessment and any examination arrangement for pupils, and a trade or journeyman test for apprentices. The final assessment also expresses the expression of assessment and examination arrangement for external candidates in subjects in upper secondary education. See also the separate article on [[vurderingsordninger-kapittel]]</td>
    <td>1</td>
</tr>
<tr>
    <td><a href="#lpvurderingsordninger-kapittel (examination-and-assessment-chapter<sup>@eng</sup>)">vurderingsordninger-kapittel</a></td>
    <td>Object</td>
    <td>The final assessment includes steps for overall achievement assessment, expressions of assessment and any examination arrangement for pupils, and a trade or journeyman test for apprentices. The final assessment also expresses the expression of assessment and examination arrangement for external candidates in subjects in upper secondary education. See also the separate article on [[vurderingsordninger-kapittel]]</td>
    <td>1</td>
</tr>
<tr>
    <td>tilleggsopplysninger (comments-and-annotations<sup>@eng</sup>)</td>
    <td>Array</td>
    <td>Language versioned text for additional information.</td>
    <td>0..*</td>
</tr>
</table>

<a name="lpomfagetkapittel"></a>
#### 1.1.1. Om faget-kapittel (About the subject chapter<sup>@eng</sup>)

###### Description
Brief descriptions of the subject's relevance, values and principles (these appear as separate sections in the text under the heading "The subject's relevance and core values"), core elements, as well as interdisciplinary topics and basic skills &mdash; all under the chapter &quot;About the subject&quot;.

###### Properties, om-faget-kapittel

<table>
<tr>
    <th>Property</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>
<tr>
    <td>overskrift (heading<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">Regulatory text (Forskriftstekst)</a></td>
    <td>Heading text for the chapter Om faget (About the subject).</td>
    <td>1</td>
</tr>
<tr>
    <td><a href="#lpfagetsrelevansogverdier">fagets-relevans-og-verdier (the-relevance-and-values-of-the-subject<sup>@eng</sup>)</a></td>
    <td>Object</td>
    <td>Consists of the sections "fagets-relevans" (the relevance of the subject) and "verdier-og-prinsipper" (values and principles).</td>
    <td>1</td>
</tr>
<tr>
    <td><a href="#lpkjerneelementerifaget">kjerneelementer-i-faget (the-core-elements-of-the-subject<sup>@eng</sup>)</a></td>
    <td>Object</td>
    <td>Describes the most central concepts, areas of knowledge, ways of thinking, methods and forms of expression in the subject.</td>
    <td>1</td>
</tr>
<tr>
    <td><a href="#lptverrfagligetemaerifaget">tverrfaglige-temaer-i-faget (interdisciplinary-topics-of-the-subject<sup>@eng</sup>)</a></td>
    <td>Object</td>
    <td>Describes which of the three topics public health and life skills, democracy and citizenship, and sustainable development are relevant in the subject.</td>
    <td>1</td>
</tr>
<tr>
    <td><a href="#lpgrunnleggendeferdigheterifaget">grunnleggende-ferdigheter-i-faget (basic-skills-of-the-subject<sup>@eng</sup>)</a></td>
    <td>Object</td>
    <td>Describes how to understand the basic skills as part of the competence in the subject and as a tool for learning in the subject.</td>
    <td>1</td>
</tr>
</table>


<a name="lpfagetsrelevansogverdier"></a>
##### 1.1.1.1. Fagets relevans og verdier (The relevance and values of the subject<sup>@eng</sup>)

###### Properties, fagets-relevans-og-verdier

<table>
<tr>
    <th>Property</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>
<tr>
    <td>overskrift (heading<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">Regulatory text (Forskriftstekst)</a></td>
    <td>Heading text for the section Fagets relevans og verdier (the relevance and values of the subject).</td>
    <td>1</td>
</tr>
<tr>
    <td>fagets-relevans (the relevance of the subject<sup>@eng</sup>)</td>
    <td>Object</td>
    <td>Describes in which ways the subject is relevant to the individual pupil or apprentice, and in which ways the subject is relevant in a broad societal and working life perspective.</td>
    <td>1</td>
</tr>
<tr>
    <td>verdier-og-prinsipper (values-and-principles<sup>@eng</sup>)</td>
    <td>Object</td>
    <td>Describes how values and principles in the core curriculum are made visible in the subject.</td>
    <td>1</td>
</tr>
<tr>
    <td>forklaring (explanation<sup>@eng</sup>)</td>
    <td>Array of <a href="#spraakversjonerttekst">language versioned text</a></td>
    <td>Explains the thinking behind the curriculum group's choices and priorities for the relevance of the subject.</td>
    <td>0..*</td>
</tr>
</table>


<a name="lpfagetsrelevans"></a>
##### 1.1.1.1.1. Fagets relevans (The relevance of the subject<sup>@eng</sup>)

###### Properties, fagets-relevans

<table>
<tr>
    <th>Property</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>
<tr>
    <td>beskrivelse (description<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">Regulatory text (Forskriftstekst)</a></td>
    <td>Describes in which ways the subject is relevant to the individual pupil or apprentice, and in which ways the subject is relevant in a broad societal and working life perspective.</td>
    <td>1</td>
</tr>
<tr>
    <td>forklaring (explanation<sup>@eng</sup>)</td>
    <td>Array of <a href="#spraakversjonerttekst">language versioned text</a></td>
    <td>Explains the thinking behind the curriculum group's choices and priorities.</td>
    <td>0..*</td>
</tr>
</table>

<a name="lpverdierogprinsipper"></a>
##### 1.1.1.1.2. Verdier og prinsipper (Values and principles<sup>@eng</sup>)

###### Properties, verdier-og-prinsipper

<table>
<tr>
    <th>Property</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>
<tr>
    <td>beskrivelse (description<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">Regulatory text (Forskriftstekst)</a></td>
    <td>Describes how values and principles in the core curriculum are made visible in the subject.</td>
    <td>1</td>
</tr>
<tr>
    <td>forklaring (explanation<sup>@eng</sup>)</td>
    <td>Array of <a href="#spraakversjonerttekst">language versioned text</a></td>
    <td>Explains the thinking behind the curriculum group's choices and priorities.</td>
    <td>0..*</td>
</tr>
</table>

<a name="lpkjerneelementerifaget"></a>
##### 1.1.1.2. Kjerneelementer i faget (The subject's core elements<sup>@eng</sup>)

###### Properties, kjerneelementer-i-faget

<table>
<tr>
    <th>Property</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>
<tr>
    <td>overskrift (heading<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">Regulatory text (Forskriftstekst)</a></td>
    <td>Heading text for the section Kjerneelementer i faget (the core elements of the subject).</td>
    <td>1</td>
</tr>
<tr>
    <td><a href="#lpkjerneelementer">kjerneelementer</a></td>
    <td>Array</a></td>
    <td>Describes and refers to the most central concepts, areas of knowledge, ways of thinking, methods and forms of expression in the subject.</td>
    <td>1..*</td>
</tr>
</table>



<a name="lpkjerneelementer"></a>
##### 1.1.1.2.1. Kjerneelementer (Core elements<sup>@eng</sup>)

###### Properties, kjerneelementer

<table>
<tr>
    <th>Property</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>
<tr>
    <td>overskrift (heading<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">Regulatory text (Forskriftstekst)</a></td>
    <td>Heading text for the core element.</td>
    <td>1</td>
</tr>
<tr>
    <td>beskrivelse (description<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">Regulatory text (Forskriftstekst)</a></td>
    <td>Description of the core element.</td>
    <td>1</td>
</tr>
<tr>
    <td>forklaring (explanation<sup>@eng</sup>)</td>
    <td>Array of <a href="#spraakversjonerttekst">language versioned text</a></td>
    <td>Explains the thinking behind the curriculum group's choices and priorities for the core element.</td>
    <td>0..*</td>
</tr>
<tr>
    <td>referanse (reference<sup>@eng</sup>)</td>
    <td><a href="#referanse">Referanse</a> til <a href="#kjerneelement">Kjerneelement</a></td>
    <td>Reference to the core element.</td>
    <td>1</td>
</tr>
</table>

<a name="lptverrfagligetemaerifaget"></a>
##### 1.1.1.3. Tverrfaglige temaer i faget (The subject's interdisciplinary topics<sup>@eng</sup>)
Interdisciplinary topics are arranged in the following way in the curriculum document:<br>
First a heading object for the chapter in the curriculum text, then an array of text objects for each interdisciplinary topic that appears in the curriculum. Each of these text objects has its own references to respective occurrences of the "global" type 'tverrfaglig_tema_lk20' (grep-type). In other words - the text object in the curriculum is about how the current interdisciplinary theme is solved in this curriculum, and points further to the general occurrence of the type 'tverrfaglig_tema_lk20' (see <a href="https://data.udir.no/kl06/v201906/tverrfaglige-temaer-lk20">array of occurrences</a>) which can be used by all curricula as a reference. This is solved in the same way for <a href="#lpgrunnleggendeferdigheterifaget">"Grunnleggende ferdigheter"</a> (Basic skills<sup>@eng</sup>).
###### Properties, tverrfaglige-temaer-i-faget

<table>
<tr>
    <th>Property</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>
<tr>
    <td>overskrift (heading<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">Regulatory text (Forskriftstekst)</a></td>
    <td>Heading text for the section Tverrfaglige temaer i faget (the interdisciplinary topics of the subject).</td>
    <td>1</td>
</tr>
<tr>
    <td><a href="#lptverrfagligetemaer">tverrfaglige-temaer</a></td>
    <td>Array</td>
    <td>Describes and refers to which of the three interdisciplinary topics public health and life skills, democracy and citizenship, and sustainable development are relevant in the subject.</td>
    <td>0..*</td>
</tr>
</table>
<comment>
<a name="lptverrfagligetemaer"></a>
##### 1.1.1.3.1. Tverrfaglige temaer (Interdisciplinary topics<sup>@eng</sup>)

###### Properties, tverrfaglige-temaer

<table>
<tr>
    <th>Property</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>
<tr>
    <td>overskrift (heading<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">Regulatory text (Forskriftstekst)</a></td>
    <td>Heading text for the interdisciplinary topic.</td>
    <td>1</td>
</tr>
<tr>
    <td>beskrivelse (description<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">Regulatory text (Forskriftstekst)</a></td>
    <td>Description of the interdisciplinary topic.</td>
    <td>1</td>
</tr>
<tr>
    <td>forklaring (explanation<sup>@eng</sup>)</td>
    <td>Array of <a href="#spraakversjonerttekst">language versioned text</a></td>
    <td>Explains the thinking behind the curriculum group's choices and priorities for the interdisciplinary topic.</td>
    <td>0..*</td>
</tr>
<tr>
    <td>referanse (reference<sup>@eng</sup>)</td>
    <td><a href="#referanse">Referanse</a> til <a href="#tverrfagligtema">Tverrfaglig tema</a></td>
    <td>Reference to the interdisciplinary topic.</td>
    <td>1</td>
</tr>
</table>

<a name="lpgrunnleggendeferdigheterifaget"></a>
##### 1.1.1.4. Grunnleggende ferdigheter i faget (The subject's Basic skills<sup>@eng</sup>)
Basic skills are arranged in the following way in the curriculum document:<br>
First a heading object for the chapter in the curriculum text, then an array of text objects for each basic skill that appears in the curriculum. Each of these text objects has its own references to respective occurrences of the "global" type 'grunnleggende_ferdighet_lk20' (grep-type). In other words - the text object in the curriculum is about how the relevant basic skill is solved in this curriculum, and points further to the general occurrence of the type 'grunnleggende_ferdighet_lk20' (see <a href="https://data.udir.no/kl06/v201906/grunnleggende-ferdigheter-lk20">array of occurrences</a>) which can be used by all curricula as a reference. This is solved in the same way for <a href="#lptverrfagligetemaer">Tverrfaglige temaer</a> (Interdisciplinary topics<sup>@eng</sup>).

###### Properties, grunnleggende-ferdigheter-i-faget

<table>
<tr>
    <th>Property</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>
<tr>
    <td>overskrift (heading<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">Regulatory text (Forskriftstekst)</a></td>
    <td>Heading text for the section Grunnleggende ferdigheter i faget (the basic skills of the subject).</td>
    <td>1</td>
</tr>
<tr>
    <td><a href="#lpgrunnleggendeferdigheter">grunnleggende-ferdigheter</a></td>
    <td>Array</td>
    <td>Describes and refers to how to understand the basic skills as part of the competence in the subject and as a tool for learning in the subject.</td>
    <td>1..*</td>
</tr>
</table>

<a name="lpgrunnleggendeferdigheter"></a>
##### 1.1.1.4.1. Grunnleggende ferdigheter

###### Properties, grunnleggende-ferdigheter (basic-skills<sup>@eng</sup>)

<table>
<tr>
    <th>Property</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>
<tr>
    <td>overskrift (heading<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">Regulatory text (Forskriftstekst)</a></td>
    <td>Heading text for the basic skill.</td>
    <td>1</td>
</tr>
<tr>
    <td>beskrivelse (description<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">Regulatory text (Forskriftstekst)</a></td>
    <td>Description of the basic skill.</td>
    <td>1</td>
</tr>
<tr>
    <td>forklaring (explanation<sup>@eng</sup>)</td>
    <td>Array of <a href="#spraakversjonerttekst">language versioned text</a></td>
    <td>Explains the thinking behind the curriculum group's choices and priorities for the basic skill.</td>
    <td>0..*</td>
</tr>
<tr>
    <td>referanse (reference<sup>@eng</sup>)</td>
    <td><a href="#referanse">Referanse</a> til <a href="#grunnleggendeferdighet">Grunnleggende ferdighet</a></td>
    <td>Reference to the basic skill.</td>
    <td>1</td>
</tr>
</table>

<a name="lpkompetansemaalkapittel"></a>
#### 1.1.2. Kompetansemål kapittel (Competence aim chapter<sup>@eng</sup>)

###### Description
The competence aims in the subject describe what competence a pupil or apprentice is to have achieved after completing training at a given level or year level.

###### Properties, kompetansemaal-kapittel
<table>
<tr>
    <th>Property</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>
<tr>
    <td>overskrift (heading<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">Regulatory text (Forskriftstekst)</a></td>
    <td>Heading text for the chapter Kompetansemål (competence aims).</td>
    <td>1</td>
</tr>
<tr>
    <td><a href="type_kompetansemaalsett_lk20">kompetansemaalsett</a></td>
    <td>Array of <a href="#referanse">referanser</td>
    <td>Sets of competence aims that apply to a specified set of year levels or levels</td>
    <td>1..*</td>
</tr>
</table>

<a name="lpvurderingkapittel"></a>
<a name="lpvurderingsordningkapittel"></a>
#### 1.1.3.a Vurderingsordning-kapittel (Examination and assessment chapter)
###### Description
**Status November 2026:** This variant (a) no longer occurs in the data. All LK20 curricula have variant b, which is described in [1.1.3.b Vurderingsordninger-kapittel](#lpvurderingsordningerkapittel).

This part comes out in the data in two different ways, but with basically the same meaning content. The first variant (this one) is the original, while the second is described below (see [1.1.3.b Vurderingsordninger-kapittel](#lpvurderingsordningerkapittel)). The reason why we have two variants is that just after we launched the first published curricula in LK20, we were ordered to divide the text with headings that support accessibility requirements. In order not to break the contract in the v201906 version, we have therefore chosen to publish both variants. The version that supports accessibility requirements is thus 1.1.3.b which is described below.

The description object in the examination and assessment chapter consists of a language-versioned array of regulatory text. The content of the attribute "text" can potentially be divided into the following four &lt;p&gt;-section describing
- standpunktvurdering (overall achievement assessment<sup>@eng</sup>)
- eksamen for elever (examination for pupils<sup>@eng</sup>)
- eksamen for privatister (examination for external candidates<sup>@eng</sup>)
- sluttvurdering (final assessment<sup>@eng</sup>)

The final assessment includes steps for overall achievement assessment, expressions of assessment and any examination arrangement for pupils, and a trade or journeyman test for apprentices. The final assessment also expresses the expression of assessment and examination arrangement for external candidates in subjects in upper secondary education.

**The overall examination arrangement is under revision, and we will digitize this further (more data-centric and less prose) once the structure and content have been determined.**<br><br>
See also more about assessment in [Fagkoder (subject codes<sup>@eng</sup>)](eng_type_fagkode).
###### Properties, vurderingsordning-kapittel

<table>
<tr>
    <th>Property</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>
<tr>
    <td>overskrift (heading<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">Regulatory text (Forskriftstekst)</a></td>
    <td>Heading text for the chapter Vurderingsordning (assessment scheme).</td>
    <td>1</td>
</tr>
<tr>
    <td>beskrivelse (description<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">Regulatory text (Forskriftstekst)</a></td>
    <td>Description of assessment schemes for the different target groups for the subject.</td>
    <td>1</td>
</tr>
</table>


<a name="lpvurderingsordningerkapittel"></a>
#### 1.1.3.b Vurderingsordninger-kapittel (Examination and assessment chapter<sup>@eng</sup>)
###### Description
This part comes out in the data in two different ways, but with basically the same meaning content. The new variant (this one) is described below, while the original is described in the previous section (see [1.1.3.a Vurderingsordning-kapittel](#lpvurderingsordningkapittel)). The reason why we have two variants is that just after we launched the first published curricula in LK20, we were ordered to divide the text with headings that support accessibility requirements. In order not to break the contract in the v201906 version, we have therefore chosen to publish both variants. The version that supports accessibility requirements is thus this one, described below.

The description can potentially be divided into the following four language versioned objects (each with its own heading and description), where "overskrift" (heading) can be:
- Standpunktvurdering (overall achievement assessment)
- Eksamen for elever (examination for pupils)
- Eksamen for privatister (examination for external candidates)
- Sluttvurdering (final assessment)

The final assessment includes steps for overall achievement assessment, expressions of assessment and any examination arrangement for pupils, and a trade or journeyman test for apprentices. The final assessment also expresses the expression of assessment and examination arrangement for external candidates in subjects in upper secondary education.

###### Properties, vurderingsordninger-kapittel (Examination and assessment chapter<sup>@eng</sup>)
<table>
<tr>
    <th>Property</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>
<tr>
    <td>overskrift (heading<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">Regulatory text (Forskriftstekst)</a></td>
    <td>Heading text for the chapter Vurderingsordning (assessment scheme).</td>
    <td>1</td>
</tr>
<tr>
    <td>vurderingsordninger</td>
    <td>Array of <a href="#lpvurderingsordninger">Vurderingsordninger</a> (objekter)</a></td>
    <td>The objects in the array are detailed in the next table.</td>
    <td>1..*</td>
</tr>
</table>


<a name="lpvurderingsordninger"></a>
#### 1.1.3.b.1 Vurderingsordninger
###### Properties, vurderingsordninger
<table>
<tr>
    <th>Property</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>
<tr>
    <td>overskrift (heading<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">Regulatory text (Forskriftstekst)</a></td>
    <td>Heading text for the current assessment scheme in the chapter Vurderingsordning.</td>
    <td>1</td>
</tr>
<tr>
    <td>beskrivelse (description<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">Regulatory text (Forskriftstekst)</a></td>
    <td>Description of the current assessment scheme.</td>
    <td>1</td>
</tr>
</table>

All LK20 curricula in Grep now use this variant (variant b). Variant a no longer occurs in the data (checked November 2026: none of the 516 LK20 curricula has it). The table for variant a is kept as documentation.

The examination and assessment schemes are under revision, and we will digitize this further (more data-centric and less prose) once the structure and content have been determined.

In RDF/SPARQL the content of the examination and assessment scheme is flattened into the properties vurderingsordning-standpunkt, vurderingsordning-eksamen-elev, vurderingsordning-eksamen-privatist, vurderingsordning-eksamen-deltaker, vurderingsordning-modulvurdering and vurderingsordning-sluttvurdering. In RDF/SPARQL and other data-centric use of Grep, prose is not as important since the meaning content of this section is better expressed via data from the administrative coding system (subject codes, teaching subjects and programme areas related to the curriculum).

Read more about assessment at [Fagkoder](eng_type_fagkode).

<a name="spesielledatatyperogregler"></a>
## 2. Special data types, common classes and rules
<a href="spesielle-datatyper-fellesklasser-og-regler">See the separate article on special data types, common classes and rules</a> (in Norwegian), which the tables above refer to among other things.
