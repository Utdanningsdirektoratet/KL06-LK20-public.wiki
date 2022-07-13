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
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned regulatory text</a></td>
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
##### 1.1.1.1. Fagets relevans og verdier

###### Attributter, fagets-relevans-og-verdier

<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>

<tr><td>overskrift</td><td>Array av <a href="#forskriftstekst">Forskriftstekst</a></td><td>Overskriftstekst til seksjonen <i>Fagets relevans og verdier</i>.</td><td>1..*</td></tr>

<tr><td>fagets-relevans</td><td>Objekt</td><td>Beskriver på hvilke måter faget er relevant for den enkelte eleven eller lærlingen, og på hvilke måter faget er relevant i et bredt samfunns- og arbeidslivsperspektiv.</td><td>1</td></tr>

<tr><td>verdier-og-prinsipper</td><td>Objekt</td><td>Beskriver hvordan verdier og prinsipper i overordnet del er synliggjort i faget.</td><td>1</td></tr>

<tr><td>forklaring</td><td>Array av <a href="#spraakversjonerttekst">Språkversjonert tekst</a></td><td>Forklarer tankene bak læreplangruppens valg og prioriteringer for <i>Fagets relevans</i>. </td><td>0..*</td></tr>
</table>


<a name="lpfagetsrelevans"></a>
##### 1.1.1.1.1. Fagets relevans

###### Attributter, fagets-relevans

<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>

<tr><td>beskrivelse</td><td>Array av <a href="#forskriftstekst">Forskriftstekst</a></td><td>Beskriver på hvilke måter faget er relevant for den enkelte eleven eller lærlingen, og på hvilke måter faget er relevant i et bredt samfunns- og arbeidslivsperspektiv.</td><td>1..*</td></tr>

<tr><td>forklaring</td><td>Array av <a href="#spraakversjonerttekst">Språkversjonert tekst</a></td><td>Forklarer tankene bak læreplangruppens valg og prioriteringer. </td><td>0..*</td></tr>
</table>

<a name="lpverdierogprinsipper"></a>
##### 1.1.1.1.2. Verdier og prinsipper

###### Attributter, verdier-og-prinsipper

<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>

<tr><td>beskrivelse</td><td>Array av <a href="#forskriftstekst">Forskriftstekst</a></td><td>Beskriver hvordan verdier og prinsipper i overordnet del er synliggjort i faget.</td><td>1..*</td></tr>

<tr><td>forklaring</td><td>Array av <a href="#spraakversjonerttekst">Språkversjonert tekst</a></td><td>Forklarer tankene bak læreplangruppens valg og prioriteringer. </td><td>0..*</td></tr>
</table>

<a name="lpkjerneelementerifaget"></a>
##### 1.1.1.2. Kjerneelementer i faget

###### Attributter, kjerneelementer-i-faget

<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>

<tr><td>overskrift</td><td>Array av <a href="#forskriftstekst">Forskriftstekst</a></td><td>Overskriftstekst til seksjonen <i>Kjerneelementer i faget.</i></td><td>1..*</td></tr>

<tr><td><a href="#lpkjerneelementer">kjerneelementer</a></td><td>Array</a></td><td>Beskriver og refererer til de mest sentrale begrepene, kunnskapsområdene, tenkemåtene, metodene og uttrykksformene i faget.</td><td>1..*</td></tr>
</table>

<a name="lpkjerneelementer"></a>
##### 1.1.1.2.1. Kjerneelementer

###### Attributter, kjerneelementer

<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>

<tr><td>overskrift</td><td>Array av <a href="#forskriftstekst">Forskriftstekst</a></td><td>Overskriftstekst til kjerneelement.</i></td><td>1..*</td></tr>

<tr><td>beskrivelse</td><td>Array av <a href="#forskriftstekst">Forskriftstekst</a></td><td>Beskrivelse av kjerneelement.</td><td>1..*</td></tr>

<tr><td>forklaring</td><td>Array av <a href="#spraakversjonerttekst">Språkversjonert tekst</a></td><td>Forklarer tankene bak læreplangruppens valg og prioriteringer for kjerneelementet.</td><td>0..*</td></tr>

<tr><td>referanse</td><td><a href="#referanse">Referanse</a> til <a href="#kjerneelement">Kjerneelement</a></td><td>Referanse til kjerneelement.</td><td>1</td></tr>
</table>

<a name="lptverrfagligetemaerifaget"></a>
##### 1.1.1.3. Tverrfaglige temaer i faget
Tverrfaglige temaer er ordnet på følgende måte i læreplandokumentet:<br>
Først et overskriftsobjekt for kapittelet i læreplanteksten, deretter et array av tekstobjekter for hvert tverrfaglig tema som forekommer i læreplanen. Hvert av disse tekstobjektene har hver sine referanser til respektive forekomster av den "globale" typen 'tverrfaglig_tema_lk20' (grep-type). Med andre ord – tekstobjektet i læreplanen handler om hvordan det aktuelle tverrfaglige temaet er løst i denne læreplanen, og peker videre til den generelle forekmsten av typen 'tverrfaglig_tema_lk20' (se <a href="https://data.udir.no/kl06/v201906/tverrfaglige-temaer-lk20">liste over forekomster</a>) som kan brukes av alle læreplaner som referanse. Dette er løst på samme måte for <a href="#lpgrunnleggendeferdigheterifaget">Grunnleggende ferdigheter</a>.
###### Attributter, tverrfaglige-temaer-i-faget

<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>

<tr><td>overskrift</td><td>Array av <a href="#forskriftstekst">Forskriftstekst</a></td><td>Overskriftstekst til seksjonen <i>Tverrfaglige temaer i faget.</i></td><td>1..*</td></tr>

<tr><td><a href="#lptverrfagligetemaer">tverrfaglige-temaer</a></td><td>Array</td><td>Beskriver og refererer til hvilke av de tre tverrfaglige temaene <i>folkehelse og livsmestring</i>, <i>demokrati og medborgerskap</i> og <i>bærekraftig utvikling</i> som er aktuelle i faget.</td><td>0..*</td></tr>
</table>
<comment>
<a name="lptverrfagligetemaer"></a>
##### 1.1.1.3.1. Tverrfaglige temaer

###### Attributter, tverrfaglige-temaer

<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>

<tr><td>overskrift</td><td>Array av <a href="#forskriftstekst">Forskriftstekst</a></td><td>Overskriftstekst til tverrfaglig tema.</i></td><td>1..*</td></tr>

<tr><td>beskrivelse</td><td>Array av <a href="#forskriftstekst">Forskriftstekst</a></td><td>Beskrivelse av tverrfaglig tema.</td><td>1..*</td></tr>

<tr><td>forklaring</td><td>Array av <a href="#spraakversjonerttekst">Språkversjonert tekst</a></td><td>Forklarer tankene bak læreplangruppens valg og prioriteringer for tverrfaglig tema.</td><td>0..*</td></tr>

<tr><td>referanse</td><td><a href="#referanse">Referanse</a> til <a href="#tverrfagligtema">Tverrfaglig tema</a></td><td>Referanse til tverrfaglig tema.</td><td>1</td></tr>
</table>

<a name="lpgrunnleggendeferdigheterifaget"></a>
##### 1.1.1.4. Grunnleggende ferdigheter i faget
Grunnleggende ferdigheter er ordnet på følgende måte i læreplandokumentet:<br>
Først et overskriftsobjekt for kapittelet i læreplanteksten, deretter et array av tekstobjekter for hver grunnleggende ferdighet som forekommer i læreplanen. Hvert av disse tekstobjektene har hver sine referanser til respektive forekomster av den "globale" typen 'grunnleggende_ferdighet_lk20' (grep-type). Med andre ord – tekstobjektet i læreplanen handler om hvordan den aktuelle grunnleggende ferdigheten er løst i denne læreplanen, og peker videre til den generelle forekmsten av typen 'grunnleggende_ferdighet_lk20' (se <a href="https://data.udir.no/kl06/v201906/grunnleggende-ferdigheter-lk20">liste over forekomster</a>) som kan brukes av alle læreplaner som referanse. Dette er løst på samme måte for <a href="#lptverrfagligetemaer">Tverrfaglige temaer</a>.
###### Attributter, grunnleggende-ferdigheter-i-faget

<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>

<tr><td>overskrift</td><td>Array av <a href="#forskriftstekst">Forskriftstekst</a></td><td>Overskriftstekst til seksjonen <i>Grunnleggende ferdigheter i faget.</i></td><td>1..*</td></tr>

<tr><td><a href="#lpgrunnleggendeferdigheter">grunnleggende-ferdigheter</a></td><td>Array</td><td>Beskriver og refererer til hvordan forstå de grunnleggende ferdighetene som del av kompetansen i faget og som redskap for læring i faget.</td><td>1..*</td></tr>
</table>

<a name="lpgrunnleggendeferdigheter"></a>
##### 1.1.1.4.1. Grunnleggende ferdigheter

###### Attributter, grunnleggende-ferdigheter

<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>

<tr><td>overskrift</td><td>Array av <a href="#forskriftstekst">Forskriftstekst</a></td><td>Overskriftstekst til grunnleggende ferdighet.</i></td><td>1..*</td></tr>

<tr><td>beskrivelse</td><td>Array av <a href="#forskriftstekst">Forskriftstekst</a></td><td>Beskrivelse av grunnleggende ferdighet.</td><td>1..*</td></tr>

<tr><td>forklaring</td><td>Array av <a href="#spraakversjonerttekst">Språkversjonert tekst</a></td><td>Forklarer tankene bak læreplangruppens valg og prioriteringer for grunnleggende ferdighet.</td><td>0..*</td></tr>

<tr><td>referanse</td><td><a href="#referanse">Referanse</a> til <a href="#grunnleggendeferdighet">Grunnleggende ferdighet</a></td><td>Referanse til grunnleggende ferdighet.</td><td>1</td></tr>
</table>

<a name="lpkompetansemaalkapittel"></a>
#### 1.1.2. Kompetansemål kapittel

###### Beskrivelse 
Kompetansemålene i faget beskriver hvilken kompetanse en elev eller lærling skal ha oppnådd etter endt opplæring på et gitt nivå eller trinn.

###### Attributter, kompetansemaal-kapittel
<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>

<tr><td>overskrift</td><td>Array av <a href="#forskriftstekst">Forskriftstekst</a></td><td>Overskriftstekst til kapittelet <i>Kompetansemål</i>.</i></td><td>1..*</td></tr>

<tr><td><a href="type_kompetansemaalsett_lk20">kompetansemaalsett</a></td><td>Array av <a href="#referanse">referanser</td><td>Sett med kompetansemål som gjelder for et angitt sett med årstrinn eller nivå</i></td><td>1..*</td></tr>
</table>

<a name="lpvurderingsordningkapittel"></a>
#### 1.1.3.a Vurderingsordning-kapittel
###### Beskrivelse 
Denne delen kommer ut i dataene på to ulike måter, men med prinsipielt samme meningsinnhold. Den første varianten (denne) er den opprinnelige, mens den andre er beskrevet nedenfor (se [1.1.3.b Vurderingsordninger-kapittel](#lpvurderingsordningerkapittel)). Grunnen til at vi har to varianter, er at like etter at vi gikk ut med de første publiserte læreplanene i LK20, fikk vi pålegg om å dele opp teksten med overskrifter som støtter tilgjengelighetskrav. For ikke å bryte kontrakten i v201906, har vi derfor valgt å heller legge ut begge variantene. Den versjonen som støtter tilgjengelighetskrav er altså 1.1.3.b som er beskrevet nedenfor.

Beskrivelse-objektet i vurderingsordning-kapittelet består av et språkversjonert array av forskriftstekst. Innholdet i "tekst": kan potensielt være delt opp i følgende fire &lt;p&gt;-avsnitt som handler om
- standpunktvurdering
- eksamen for elever
- eksamen for privatister
- sluttvurdering

Sluttvurderingen omfatter trinn for standpunktvurdering, vurderingsuttrykk og eventuell eksamensordning for elever og fag- eller svenneprøve for lærlinger. Sluttvurderingen uttrykker også vurderingsuttrykk og eksamensordning for privatister i fag i videregående opplæring.

**Vurderingsordningene er under revidering, og vi vil digitalisere  dette ytterligere (mer data-sentrisk og mindre prosa) når struktur og innhold er fastsatt.**<br><br>
Se også mer om vurdering under [Fagkoder](type_fagkode.md).
###### Attributter, vurderingsordning-kapittel

<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>

<tr><td>overskrift</td><td>Array av <a href="#forskriftstekst">Forskriftstekst</a></td><td>Overskriftstekst til kapittelet <i>Virderingsordning</i>.</i></td><td>1..*</td></tr>

<tr><td>beskrivelse</td><td>Array av <a href="#forskriftstekst">Forskriftstekst</a></td><td>Beskrivelse av vurderingsordninger for de ulike målgruppene for faget.</td><td>1..*</td></tr>
</table>


<a name="lpvurderingsordningerkapittel"></a>
#### 1.1.3.b Vurderingsordninger-kapittel
###### Beskrivelse 
Denne delen kommer ut i dataene på to ulike måter, men med prisnipielt samme meningsinnhold. Den nye varianten (denne) er bekrevet nedenfor, mens den opprinnelige er beskrevet i forrige avsnitt (se [1.1.3.a Vurderingsordning-kapittel](#lpvurderingsordningkapittel)). Grunnen til at vi har to varianter, er at like etter at vi gikk ut med de første publiserte læreplanene i LK20, fikk vi pålegg om å dele opp teksten med overskrifter som støtter tilgjengelighetskrav. For ikke å bryte kontrakten i v201906, har vi derfor valgt å heller legge ut begge variantene. Den versjonen som støtter tilgjengelighetskrav er altså denne som er beskrevet nedenfor.

Beskrivelsen kan potensielt være delt opp i følgende fire språkversjonerte objekter (med hver sin overskrift og beskrivelse), der "overskrift" kan være:
- Standpunktvurdering
- Eksamen for elever
- Eksamen for privatister
- Sluttvurdering

Sluttvurderingen omfatter trinn for standpunktvurdering, vurderingsuttrykk og eventuell eksamensordning for elever og fag- eller svenneprøve for lærlinger. Sluttvurderingen uttrykker også vurderingsuttrykk og eksamensordning for privatister i fag i videregående opplæring.

###### Attributter, vurderingsordninger-kapittel
<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>

<tr><td>overskrift</td><td>Array av <a href="#forskriftstekst">Forskriftstekst</a></td><td>Overskriftstekst til kapittelet <i>Vurderingsordning</i>.</i></td><td>1..*</td></tr>

<tr><td>vurderingsordninger</td><td>Array av <a href="#lpvurderingsordninger">Vurderingsordninger</a> (objekter)</a></td><td>Objektene i arrayet detaljeres videre i neste tabell.</td><td>1..*</td></tr>
</table>


<a name="lpvurderingsordninger"></a>
#### 1.1.3.b.1 Vurderingsordninger
###### Attributter, vurderingsordninger
<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>

<tr><td>overskrift</td><td>Array av <a href="#forskriftstekst">Forskriftstekst</a></td><td>Overskriftstekst til den aktuelle vurderingsordningen i kapittelet <i>Vurderingsordning</i>.</td><td>1..*</td></tr>

<tr><td>beskrivelse</td><td>Array av <a href="#forskriftstekst">Forskriftstekst</a></td><td>Beskrivelse av den aktuelle vurderingsordningen.</td><td>1..*</td></tr>
</table>

I "skrivende stund" er det ikke alle læreplaner som ennå har tatt i bruk denne varianten (variant b). I de tilfellene bør du bruke variant a. Men der variant b foreligger, anbefaler vi at du bruker denne, siden variant a ikke vedlikeholdes etter at variant b er tatt i bruk. 

Vurderingsordningene er under revidering, og vi vil digitalisere  dette ytterligere (mer data-sentrisk og mindre prosa) når struktur og innhold er fastsatt.

Ved en senere versjon av Grep-APIet, vil vi fase ut variant a og vi vil sannsynligvis beholde variant b, med de tilleggene som er resultatet av revisjonen av vurderingsordningene (om vi ikke må skrive om hele vurderings-kapittelet). Derfor – i de læreplanene der både variant a og variant b foreligger, anbefaler vi å bruke variant b.

Ved RDF/SPARQL-bruk av dette kapittelet, er det foreløpig slik at vi kun eksponerer variant a. Vi har valgt å ikke gjøre noe med dette før vi får en mer digital versjon av vurderingsordningene. I RDF/SPARQL og annen datasentrisk bruk av Grep, er ikke prosa like viktig siden meningsinnholdet av denne delen er bedre uttrykt via data fra det administrative kodeverket (fagkoder, opplæringsfag og programområder som er relatert til læreplanen).

Les mer om vurdering under [Fagkoder](type_fagkode.md).





<a name="spesielledatatyperogregler"></a>
## 2. Spesielle datatyper, fellesklasser og regler
<a href="spesielle-datatyper-fellesklasser-og-regler">Se egen artikkel om spesielle datatyper, fellesklasser og regler</a> som det blant annet er referert til i tabellene over.