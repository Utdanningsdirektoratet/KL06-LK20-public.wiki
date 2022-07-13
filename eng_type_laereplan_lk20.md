<a name="laereplan_lk20"></a>
# Curriculum (LK20), properties and associated types (and their properties)

###### Version: v201906

## Table of contents
1.	[Models](#modeller)  
	* 	1.1. [Curriculum &#40;LK20&#41;](#laereplan_lk20) 
		*	1.1.1. [About the subject](#lpomfagetkapittel)  
		* 	1.1.2. [Competence aim chapter](#lpkompetansemaalkapittel)
		*  	1.1.3. [Assessment](#lpvurderingkapittel)
	* 	1.2. [Core elements](#kjerneelement)
	*  	1.3. [Interdisciplinary topics](#tverrfagligtema)
	*  	1.4. [Basic skills](#grunnleggendeferdighet)
	*  	1.5. [Competence aim set](#kompetansemaalsett)
	*  	1.6. [Competence aim](#kompetansemaal)
	*  	1.7. [Verb](#verb)
2. [Special data types, common classes and rules](#spesielledatatyperogregler)
	*	2.1. [Language codes](#spraakkoder)
	* 	2.2. [Timestamp](#tidsstempel)
	* 	2.3. [Language version text](#spraakversjonerttekst)
	*	2.4. [Regulatory text](#forskriftstekst)
	* 	2.5. [Reference](#referanse)
	*  	2.6. [Validity](#gyldighet)

<a name="modeller"></a>
## 1. Models
**laereplan_lk20 (curriculum_lk20<sup>@eng</sup>)**<br>
Curriculum (both LK06 and LK20) is one of the most central elements in Grep. Below we have tried to illustrate this with a graph showing the Grep-type  curriculum (LK20) in the context of associated types (core elements, basic skills, competence aim set, competence aims and verbs), but also how the curriculum part of Grep is connected to the administrative part of Grep via competence aim set and teaching subjects (which is the pathway to for example finding associated subject codes, programme structure (structure of available courses and apprenticeships in upper secondary education and training), etc ..<br>
![Illustrasjon: Grep as graphs (simplified)](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/grep-som-grafer-lk20-eng.png)<br>
Note that the competence aims in laereplan_lk20 is directly below the competence aim sets, in contrast to what in laereplan (LK06) was called the main subject areas. See the LK06 model below for comparison. In LK20, the competence aims directly under the competence aim set. In addition, there are references to the three types of elements under "about the subject"; core elements, interdisciplinary topics and basic skills. Note that a competency aim can be connected to anything from none to one or more of these three types at a time. For example, one competence goal can be linked to two core elements, no interdisciplinary topics and all basic skills.

**curriculum (LK06)** (in comparison)<br>
The model for the curriculum (LK06) was quite different, and is described in simplified terms in the illustration below. Note in particular that these have an extra level, "HO" (main subject area) which functioned as a container for the competence aims in a given curriculum, while in laereplan_lk20 the competence aims is directly under the competence aim set.<br>
![Illustrasjon: Curriculum LK06 and other Grep as graphs (simplified)](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/LK06-graf_eng.png)<br>
<a name="laereplan_lk20"></a>
### 1.1. Curriculum(LK20)

###### Description
Curriculum for subjects is an element that expresses the overall competence a pupil, apprentice or apprentice candidate must have after completing education at a given level / step in one or more subjects.

Curricula for subjects contain three main parts:

* <a href="#lpomfagetkapittel">about the subject</a>
* <a href="#lpkompetansemaalkapittel">competence aims</a>
* <a href="#lpvurderingkapittel">assessment</a>

###### Properties, laereplan_lk20

<table>
<tr>
    <th>Proprty</th>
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
    <td>Lokally unique identifier for the curriculum</td>
    <td>1</td>
</tr>
<tr>
    <td>uri</td>
    <td>URI</td>
    <td>Globally unique identifier for the curriculum</td>
    <td>1</td>
</tr>
<tr>
    <td>url-data</td>
    <td>URI</td>
    <td>Globally unique URL-based link to detailed information about the curriculum</td>
    <td>1</td>
</tr>
<tr>
    <td>tittel (title<sup>@eng</sup>)</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">language versioned regulatory text</a></td>
    <td>Title of the curriculum</td><td>1..*</td></tr>
</tr>
<tr>
    <td>kortform (short form<sup>@eng</sup>)</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">language versioned regulatory text</a></td>
    <td>Short form of the title of the curriculum.</td>
    <td>1..*</td></tr>
<tr>
    <td>grep-type</td>
    <td>URI</td>
    <td>Specifies the type to be "curriculum_lk20"</td>
    <td>1</td>
</tr>
<tr>
    <td>status</td>
    <td>URI</td>
    <td>Indicates whether the curriculum is "publisert" (published<sup>@eng</sup>) or "utgått" ("expired"<sup>@eng</sup>)</td>
    <td>1</td>
</tr>
<tr>
    <td>sist-endret (last-modified<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Timestamp</a></td>
    <td>Indicates when last changes were made to the curriculum</td>
    <td>1</td>
</tr>

<tr>
    <td>fastsettelsesinformasjon (determination information<sup>@eng</sup>)</td>
    <td>Object</td>
    <td>The determination information includes the time of the determination of the curriculum, language-versioned text that describes who has determined it, and the language in which the curriculum has been determined.</td>
    <td>1</td></tr>

<tr>
    <td>fagtype (subject-type<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Reference(s) to object(s) (of the type [[fagtype|eng_type_fagtype]]) which indicates the type of subject to which this curriculum belongs.<br>Definition subject type:<br>"Grouping of subjects by <a href="https://sokeresultat.udir.no/?query=udir-1"><i>Circular Udir-1-[a given year]</a></i>".<br>
(see also <a href="https://data.udir.no/kl06/v201906/fagtyper">array of subject types</a>)</td>
    <td>0..*</td>
</tr>
<tr>
    <td>tilgjengelige-spraak (available-languages<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Reference(s) to object(s) (of the type [[spraak|eng_type_spraak]] (language<sup>@eng</sup>)) indicating the languages in which the curriculum is available</td>
    <td>1..*</td>
</tr>
<tr>
    <td>opplaeringsnivaa (teaching-levels<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Reference(s) to object(s) (of the type [[opplaeringsnivaa|eng_type_opplaeringsnivaa]] (teaching_level) indicating the level of education, either "Grunnskole" (Primary school<sup>@eng</sup>) or "Videregående opplæring" (Upper secondary education<sup>@eng</sup>).</td>
    <td>1..*</td>
</tr>
<tr>
    <td>ordforklaringer (word explanations<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Reference(s) to object(s) (of the type [[ordforklaring_lk20|eng_type_oordforklaring_lk20]] to specify associated word explanations</td>
    <td>0..*</td>
</tr>

<tr>
    <td><a href="gyldighetsperiode">gyldighetsperiode</a> (validity-period<sup>@eng</sup>)</td>
    <td>Object</td>
    <td>Object holding the section on when the curriculum is valid</td>
    <td>1</td>
</tr>
<tr>
    <td>erstatter (replacing<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Reference(s) to object(s) (of the type [[laereplan|eng_type_laereplan]] or [[laereplan_lk20|eng_type_laereplan_lk20]] (curriculum<sup>@eng</sup>)) indicating which curricula this replaces.</td>
    <td>1..*</td>
</tr>
<tr>
    <td>erstattes-av (replaced-by<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Reference(s) to object(s) (of the type [[laereplan_lk20|eng_type_laereplan_lk20]] (curriculum<sup>@eng</sup>)) indicating which curricula this is replaced by.</td>
    <td>1..*</td>
</tr>
<tr>
    <td>siste-eksamen (last-examination<sup>@eng</sup>)</td>
    <td><a href="#tidsstempel">Timestamp</a></td>
    <td>Attribute for "laereplan" (curriculum) to enter the latest possible date that can be taken exam.</td><td>0..1</td>
</tr>
<tr>
    <td>merkelapper (tags<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Reference(s) to object(s) (of the type [[merkelapp|eng_type_merkelapp]]) swhich attaches to the curriculum a semantic peg / tag for marking and filtering purposes. See list of possible <a href="https://data.udir.no/kl06/v201906/merkelapper">tags</a>.</td>
    <td>0..*</td>
</tr>
<tr>
    <td><a href="#lpomfagetkapittel">om-faget-kapittel</a></td><td>Objekt</td>
    <td>Short descriptions of the subject's relevance, the subject's core elements and short subject - specific texts on values and principles in the core curriculum, interdisciplinary topics and basic skills.</td>
    <td>1</td>
</tr>
<tr>
    <td><a href="kompetansemaal-kapittel">kompetansemaal-kapittel (competence-aim-chapter<sup>@eng</sup>)</a></td>
    <td>Object</td>
    <td>Object holding the competence aim chapter for the curriculum</td>
    <td>1</td>
</tr>
<tr>
    <td><a href="lpvurderingkapittel">vurdering-kapittel</a> (assessment-chapter<sup>@eng</sup>)</td>
    <td>Object</td>
    <td>Object holding the assessment chapter of the curriculum</td>
    <td>1</td>
</tr>

<tr>
    <td><a href="#lpvurderingsordninger-kapittel">vurderingsordninger-kapittel</a> (examination-and-assesment-chapter<sup>@eng</sup>)</td>
    <td>Object</td><td>The final assessment includes year level for half-year assessment, assessment expressions and any examination arrangement for pupils and trade or journeyman’s examination for apprentices. The final assessment also expresses the assessment expression and examination arrangement for private candidates for subjects in upper secondary education.</td>
    <td>1</td>
</tr>
<tr>
    <td>tilleggsopplysninger (comments-and-annotations<sup>@eng</sup>)</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">language versioned regulatory text</a></td>
    <td>Language versioned text for additional information.</td><td>0..*</td></tr>
</table>

<a name="lpomfagetkapittel"></a>
#### 1.1.1. Om faget-kapittel (About the subject chapter<sup>@eng</sup>)

###### Description
Brief descriptions of the subject's relevance, values and principles (these appear as separate sections in the text under the heading "The subject's relevance and core values"), core elements, as well as interdisciplinary topics and basic skills &mdash; all under the chapter &quot;About the subject&quot;.

###### Properties, om-faget-kapittel

<table>
<tr>
    <th>Proprty</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>
<tr>
    <td>overskrift (heading<sup>@eng</sup>)</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">language versioned regulatory text</a></td>
    <td>Fixed heading to the About the subject chapter, eg bokmål (@nob): "Om faget" (About the subject<sup>@eng</sup>) </td>
    <td>1..*</td>
</tr>
<tr>
    <td><a href="#lpfagetsrelevansogverdier">fagets-relevans-og-verdier</a> (the-relevance-and-values-of-the-subject<sup>@eng</sup>)</td>
    <td>Object</td><td>Consists of the sections &quot;fagets-relevans&quot; (the relevance of the subject<sup>@eng</sup>) og &quot;verdier-og-prinsipper&quot; (values and principles<sup>@eng</sup>).</td>
    <td>1</td>
</tr>

<tr>
    <td><a href="#lpkjerneelementerifaget">kjerneelementer-i-faget</a> (the-core-elements-of the-subject<sup>@eng</sup>)</td>
    <td>Object</td><td>Describes the most central concepts, areas of knowledge, ways of thinking, methods and forms of expression in the subject.</td>
    <td>1</td>
</tr>
<tr>
    <td><a href="#lptverrfagligetemaerifaget">tverrfaglige-temaer-i-faget</a> (interdisciplinary-themes-in-the-subject<sup>@eng</sup>)</td>
    <td>Object</td>
    <td>Describes which of the three topics <i>health and life skills</i>, <i>democracy and citizenship</i> and <i>sustainability</i> are relevant in the subject.</td>
    <td>1</td>
</tr>
<tr>
    <td><a href="#lpgrunnleggendeferdigheterifaget">grunnleggende-ferdigheter-i-faget</a> (basic-skills-of the-subject<sup>@eng</sup>)</td><td>Object</td><td>Describes how to understand the basic skills as part of the competence in the subject and as a tool for learning in the subject.</td><td>1</td></tr>
</table>




<!-- 














KOMMET HIT







-->

<a name="lpfagetsrelevansogverdier"></a>
##### 1.1.1.1. Fagets relevans og verdier (The relevance and values of the subject<sup>@eng</sup>)

###### Properties, fagets-relevans-og-verdier

<table>
<tr>
    <th>Proprty</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>

<tr>
    <td>overskrift (heading<sup>@eng</sup>)</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">language versioned regulatory text</a></td>
    <td>Heading text for the section "The relevance and values of the subject"</td>
    <td>1..*</td>
</tr>

<tr>
    <td>fagets-relevans (the relevance of the subject<sup>@eng</sup>)</td>
    <td>Object</td><td>Describes in which ways the subject is relevant to the individual pupil or apprentice, and in which ways the subject is relevant in a broad social and working life perspective.</td>
    <td>1</td>
</tr>

<tr>
    <td>verdier-og-prinsipper (values-and-principles)</td>
    <td>Object</td><td>Describes how values and principles from the core curriculum are part of the subject.</td>
    <td>1</td>
</tr>

<tr>
    <td>forklaring</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>Explains the thoughts behind the curriculum writers' thinking and priorities for the section <i>Values-and-principles</i>.</td>
    <td>0..*</td>
</tr>
</table>


<a name="lpfagetsrelevans"></a>
##### 1.1.1.1.1. Fagets relevans (The relevance of the subject<sup>@eng</sup>))

###### Properties, fagets-relevans

<table>
<tr>
     <th>Proprty</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>

<tr>
    <td>beskrivelse (description<sup>@eng</sup>)</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">language versioned regulatory text</a></td>
    <td>Describes in which ways the subject is relevant to the individual pupil or apprentice, and in which ways the subject is relevant in a broad social and working life perspective.</td>
    <td>1..*</td></tr>

<tr>
    <td>forklaring (explanation<sup>@eng</sup>)</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>Explains the thoughts behind the curriculum writers' thinking and priorities for the section <i>The relevance of the subject</i>.</td>
    <td>0..*</td>
</tr>
</table>

<a name="lpverdierogprinsipper"></a>
##### 1.1.1.1.2. Verdier og prinsipper (Values and principles<sup>@eng</sup>)

###### Properties, verdier-og-prinsipper

<table>
<tr>
     <th>Proprty</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>

<tr>
    <td>beskrivelse (description<sup>@eng</sup>)</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">language versioned regulatory text</a></td>
    <td>Describes how values and principles in the core curriculum are part of the subject.</td>
    <td>1..*</td>
</tr>
<tr>
    <td>forklaring (explanation<sup>@eng</sup>)</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>Explains the thoughts behind the curriculum writers' thinking and priorities for the section <i>Values and principles</i>.</td>
    <td>0..*</td>
</tr>
</table>

<a name="lpkjerneelementerifaget"></a>
##### 1.1.1.2. Kjerneelementer i faget (The subject's core elements<sup>@eng</sup>)

###### Properties, kjerneelementer-i-faget

<table>
<tr>
     <th>Proprty</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>

<tr>
    <td>overskrift (heading<sup>@eng</sup>)</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">language versioned regulatory text</a></td>
    <td>Heading text for the section <i>Core elements in the subject.</i></td>
    <td>1..*</td>
</tr>

<tr>
    <td><a href="#lpkjerneelementer">kjerneelementer</a></td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Reference objects</a></td>
    <td>Describes and refers to the most central concepts, areas of knowledge, ways of thinking, methods and forms of expression in the subject.</td>
    <td>1..*</td>
</tr>
</table>



<a name="lptverrfagligetemaerifaget"></a>
##### 1.1.1.3. Tverrfaglige temaer i faget (The subject's interdisciplinary topics<sup>@eng</sup>)
Interdisciplinary topics are arranged in the following way in the curriculum document:<br>
First a heading object for the chapter in the curriculum text, then an array of text objects for each interdisciplinary topic that appears in the curriculum. Each of these text objects has its own references to respective occurrences of the "global" type 'tverrfaglig_tema_lk20' (grep-type). In other words - the text object in the curriculum is about how the current interdisciplinary theme is solved in this curriculum, and points further to the general occurrence of the type 'tverrfaglig_tema_lk20' (see <a href="https://data.udir.no/kl06/v201906/tverrfaglige-temaer-lk20">array of occurrences</a>)which can be used by all curricula as a reference. This is solved in the same way for <a href="#lpgrunnleggendeferdigheterifaget">"Grunnleggende ferdigheter" (Basic skills<sup>@eng</sup>)</a>.
###### Properties, tverrfaglige-temaer-i-faget

<table>
<tr>
    <th>Proprty</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>

<tr>
    <td>overskrift (heading<sup>@eng</sup>)</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned regulatory text</a></td>
    <td>Fixed heading to the section</td>
    <td>1..*</td>
</tr>

<tr>
    <td><a href="#lptverrfagligetemaer">tverrfaglige-temaer</a> (interdisciplinary-topics<sup>@eng</sup>)</td>
    <td>Array</td><td>Describes and refers to which of the three interdisciplinary topics <i>folkehelse og livsmestring (health and life skills<sup>@eng</sup>)</i>, <i>demokrati og medborgerskap (democracy and citizenship<sup>@eng</sup>)</i> and <i>bærekraftig utvikling (sustainability<sup>@eng</sup>)</i> are relevant to the subject.</td>
    <td>0..*</td>
</tr>

</table>
<comment>
<a name="lptverrfagligetemaer"></a>
##### 1.1.1.3.1. Tverrfaglige temaer (Interdisciplinary topics<sup>@eng</sup>)

###### Properties, tverrfaglige-temaer

<table>
<tr>
    <th>Proprty</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>

<tr>
    <td>overskrift (heading<sup>@eng</sup>)</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned regulatory text</a></td>
    <td>Fixed heading to the section</td>
    <td>1..*</td>
</tr>

<tr>
    <td>beskrivelse (description<sup>@eng</sup>)</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned regulatory text</a></td>
    <td>Description of the interdisciplinary topic in this subject.</td>
    <td>1..*</td>
</tr>

<tr>
    <td>forklaring (explanation<sup>@eng</sup>)</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>Explains the thoughts behind the curriculum writers' thinking and priorities for this interdisciplinary topic in this subject.</td>
    <td>0..*</td>
</tr>

<tr>
    <td>referanse (reference<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Reference object</a></td>
    <td>Reference to the interdisciplinary topic</td><td>1</td></tr>
</table>

<a name="lpgrunnleggendeferdigheterifaget"></a>
##### 1.1.1.4. Grunnleggende ferdigheter i faget (The subject's Basic skills<sup>@eng</sup>)
Basic skills are arranged in the following way in the curriculum document:<br>
First a heading object for the chapter in the curriculum text, then an array of text objects for each basic skill that appears in the curriculum. Each of these text objects has its own references to respective occurrences of the "global" type 'grunnleggende_ferdighet_lk20' (grep-type). In other words - the text object in the curriculum is about how the relevant basic skill is solved in this curriculum, and points further to the general occurrence of the type 'grunnleggende_ferdighet_lk20' (see <a href="https://data.udir.no/kl06/v201906/grunnleggende-ferdigheter-lk20">array of occurrences</a>) which can be used by all curricula as a reference. This is solved in the same way for <a href="#lptverrfagligetemaer">Tverrfaglige temaer</a> (Interdisciplinary topics<sup>@eng</sup>).

###### Properties, grunnleggende-ferdigheter-i-faget

<table>
<tr>
    <th>Proprty</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>

<tr>
    <td>overskrift (heading<sup>@eng</sup>)</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned regulatory text</a></td>
    <td>Fixed heading to the section</td>
    <td>1..*</td>
</tr>
<tr>
    <td><a href="#lpgrunnleggendeferdigheter">grunnleggende-ferdigheter</a></td>
    <td>Array of objects</td>
    <td>Describes and refers to how to understand the basic skills as part of the competence in the subject and as a tool for learning in the subject.</td>
    <td>1..*</td>
</tr>
</table>

<a name="lpgrunnleggendeferdigheter"></a>
##### 1.1.1.4.1. Grunnleggende ferdigheter

###### Attributter, grunnleggende-ferdigheter (basic-skills<sup>@eng</sup>)

<table>
<tr>
    <th>Proprty</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>

<tr>
    <td>overskrift (heading<sup>@eng</sup>)</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned regulatory text</a></td>
    <td>Fixed heading to the section</td>
    <td>1..*</td>
</tr>

<tr>
    <td>beskrivelse (description<sup>@eng</sup>)</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned regulatory text</a></td>
    <td>Description of this basic skill in this subject.</td>
    <td>1..*</td>
</tr>

<tr>
    <td>forklaring (explanation<sup>@eng</sup>)</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>Explains the thoughts behind the curriculum writers' thinking and priorities for this basic skill in this subject.</td>
    <td>0..*</td>
</tr>
<tr>
    <td>referanse (reference<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Reference object</a></td>
    <td>Reference to the basic skill</td><td>1</td></tr>
</table>

<a name="lpkompetansemaalkapittel"></a>
#### 1.1.2. Kompetansemål kapittel (Cometence aim chapter)

###### Description
The competence aims in the subject describes what competence a pupil or apprentice should have acquired after completing training at a given level or year level.

###### Properties, kompetansemaal-kapittel
<table>
<tr>
    <th>Proprty</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>
<tr>
    <td>overskrift (heading<sup>@eng</sup>)</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned regulatory text</a></td>
    <td>Fixed heading to the section</td>
    <td>1..*</td>
</tr>

<tr>
    <td><a href="type_kompetansemaalsett_lk20">kompetansemaalsett</a></td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Reference objects</a></td>
    <td>Sets of competency aims that apply to a specified set of year level or level</i></td>
    <td>1..*</td></tr>
</table>

<a name="lpvurderingsordningkapittel"></a>
#### 1.1.3.a Vurderingsordning-kapittel (Examination and assesment chapter)
###### Description
This part comes out in the data in two different ways, but with basically the same meaning content. The first variant (this one) is the original, while the second is described below (see [1.1.3.b Vurderingsordninger-kapittel](#lpvurderingsordningerkapittel)). The reason why we have two variants is that just after we launched the first published curricula in LK20, we were ordered to divide the text with headings that support accessibility requirements. In order not to break the contract in the v201906 version, we have therefore chosen to publish both variants. The version that supports accessibility requirements is thus 1.1.3.b which is described below.

The description object in the examination and assessment chapter consists of a language-versioned array of regulatory text. The content of the attribute "text" can potentially be divided into the following four &lt;p&gt;-section describing
- standpunktvurdering (overall achievement grades<sup>@eng</sup>)
- eksamen for elever (examination for pupils<sup>@eng</sup>)
- eksamen for privatister (examination for private candidats<sup>@eng</sup>)
- sluttvurdering (final assessment<sup>@eng</sup>)

The final assessment includes steps for overall achievement grades, expressions of assessment and any examination arrangement for pupils and trade or journeyman test for apprentices. The final assessment also expresses the assessment expression and examination arrangement for private candidates in subjects in upper secondary education.

**The overall examination arrangement is under revision, and we will digitize this further (more data-centric and less prose) once the structure and content have been determined.**<br><br>
See also more about assessment in [Fagkoder (subject codes<sup>@eng</sup>)](eng_type_fagkode).
###### Properties, vurderingsordning-kapittel

<table>
<tr>
    <th>Proprty</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>

<tr>
    <td>overskrift (heading<sup>@eng</sup>)</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned regulatory text</a></td>
    <td>Fixed heading to the section</td>
    <td>1..*</td>
</tr>
<tr>
    <td>beskrivelse (description<sup>@eng</sup>)</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned regulatory text</a></td>
    <td>Description of the examination and assessment for the various target groups for the subject.</td>
    <td>1..*</td>
</tr>
</table>


<a name="lpvurderingsordningerkapittel"></a>
#### 1.1.3.b Vurderingsordninger-kapittel (Examination and assesment chapter<sup>@eng</sup>)
###### Beskrivelse 
This part comes out in the data in two different ways, but with basically the same meaning content. The first variant (this one) is the original, while the second is described below (see [1.1.3.b Vurderingsordninger-kapittel](#lpvurderingsordningerkapittel)). The reason why we have two variants is that just after we launched the first published curricula in LK20, we were ordered to divide the text with headings that support accessibility requirements. In order not to break the contract in the v201906 version, we have therefore chosen to publish both variants. The version that supports accessibility requirements is thus 1.1.3.b which is described below.

The description object in the examination and assessment chapter consists of a language-versioned array of regulatory text. The content of the attribute "text" can potentially be divided into the following four &lt;p&gt;-section describing
- standpunktvurdering (overall achievement grades<sup>@eng</sup>)
- eksamen for elever (examination for pupils<sup>@eng</sup>)
- eksamen for privatister (examination for private candidats<sup>@eng</sup>)
- sluttvurdering (final assessment<sup>@eng</sup>)

The final assessment includes steps for overall achievement grades, expressions of assessment and any examination arrangement for pupils and trade or journeyman test for apprentices. The final assessment also expresses the assessment expression and examination arrangement for private candidates in subjects in upper secondary education.

**The overall examination arrangement is under revision, and we will digitize this further (more data-centric and less prose) once the structure and content have been determined.**<br><br>
See also more about assessment in [Fagkoder (subject codes<sup>@eng</sup>)](eng_type_fagkode).

###### Properties, vurderingsordninger-kapittel (Examination and assesment chapter<sup>@eng</sup>)
<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>

<tr><td>overskrift</td><td>Array av <a href="#forskriftstekst">Forskriftstekst</a></td><td>Overskriftstekst til kapittelet <i>Vurderingsordning</i>.</i></td><td>1..*</td></tr>

<tr><td>vurderingsordninger</td><td>Array av <a href="#lpvurderingsordninger">Vurderingsordninger</a> (objekter)</a></td><td>Objektene i arrayet detaljeres videre i neste tabell.</td><td>1..*</td></tr>
</table>


<a name="lpvurderingsordninger"></a>
#### 1.1.3.b.1 Vurderingsordninger
###### Attributter, vurderingsordninger
<table>
<tr>
    <th>Proprty</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>
<tr>
    <td>overskrift (heading<sup>@eng</sup>)</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">language versioned regulatory text</a></td>
    <td>Fixed heading to the section</td>
    <td>1..*</td>
</tr>
<tr>
    <td>overskrift (heading<sup>@eng</sup>)</td><td>Array av <a href="#forskriftstekst">Forskriftstekst</a></td><td>Heading text for the current examination and assesment in the examination and assesment chapter</td>
    <td>1..*</td>
</tr>

<tr>
    <td>beskrivelse</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">language versioned regulatory text</a></td>
    <td>Description of the actual  examination and assesment scheme.</td>
    <td>1..*</td>
</tr>
</table>

At the time of writing, not all curricula have yet adopted this variant (variant b). In those cases, you should use variant a. However, where variant b is present, we recommend that you use this, since variant a is not maintained after variant b has been used.

The examination and assessment schemes are under revision, and we will digitize this further (more data-centric and less prose) once the structure and content have been determined.

In a later version of the Grep API, we will phase out variant a and we will probably keep variant b, with the additions that are the result of the revision of the assessment schemes (unless we have to write about the entire assessment chapter). Therefore - in the curricula where both variant a and variant b exist, we recommend using variant b.

In the case of RDF / SPARQL use of this chapter, it is currently the case that we only expose variant a. We have chosen not to do anything about this until we get a more digital version of the assessment schemes. In RDF / SPARQL and other data-centric use of Grep, prose is not as important since the meaning content of this section is better expressed via data from the administrative coding system (subject codes, training subjects and programme areas related to the curriculum).

Read more about assessment at [Fagkoder](eng_type_fagkode).