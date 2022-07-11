> - This page is part of
>    - [[Mer i dybden]]<sup>@nob</sup> (more in depth)
>    - [[List of all types / classes in Grep|engListe-over-alle-typene-i-Grep]]
> - See also glossary lookup on [[fagkode]]<sup>@nob</sup>

<a name="fagkode"></a>
# 1. fagkode (subject-code<sup>@eng</sup>)
###### Description
Element that acts as an identifier for a subject or single part of a subject, for precisely to enter training, examination implementation, evaluation and documentation, such as MAT0011 "Mathematics 10. year level, orally exam".

###### Properties, fagkode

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
    <td>Globally unique identifier for the subject code</td>
    <td>1</td>
</tr>
<tr>
    <td>kode (code<sup>@eng</sup>)</td>
    <td>String</td>
    <td>Lokally unique identifier for the subject code</td>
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
Reference(s) to objects (of type [[merkelapp|type_merkelapp]]) that associate the subject code with a semantic peg / tag for marking and filtering purposes. See list of possible <a href="https://data.udir.no/kl06/v201906/merkelapper">merkelapper</a>.</td><td>0..*</td>
</tr>

<tr>
    <td><a href="#vurderingsordning">vurderingsordning</a> (examination-and-assesment<sup>@eng)</td>
    <td>Array</td>
    <td>Array of objects (for pupil and external candidate, respectively) that collect information about the examination and assessment scheme.</td>
    <td>0..*</td>
</tr>

<tr>
    <td>opplaeringsfag (teaching-subject<sup>eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Reference to objects (of the grep-type [[opplaeringsfag|type_opplaeringsfag]]) which indicates what a group of pupils / apprentices / private candidates should be taught (acts as a bridge between subject code and curriculum in the data model)</td>
    <td>0..*</td>
</tr>

<tr>
    <td>benyttes-sammen-med (used-together-with<sup>@eng)</sup></td>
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
    <td>1</td>
</tr>

<tr>
    <td>omfang-vitnemaal (extent-diploma<sup>@eng</sup>)</td>
    <td>Int</td>
    <td>Attribute for "fagkode" (subject code) to specify how many hours (units of 60 minutes) which is applied to the diploma.</td>
    <td>1</td>
</tr>

<tr>
    <td>&#128721  <i>omfang-til-naa (extent-until-now<sup>@eng</sup>)</i></td>
    <td><i>Int</i></td>
    <td><i>Attributes that are no longer in use, but exist for some previous subject codes. This was used to indicate how many hours (60 min. units) the student has so far achieved by interrupting multi-year subjects. Today, subject codes apply for one year step at a time, and we use rather "omfang-totalt" (extent-total<sup>@eng</sup>) and "omfang-vitnemaal" (extent-diploma<sup>@eng</sup>) to express the same.</i></td>
    <td><i>1</i></td>
</tr>

<tr>
    <td><a href="#naar-kan-man-ta-eksamen">naar-kan-man-ta-eksamen</a> (when-can-you-have-exams<sup>~@eng</sup>)</td>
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
    <td><a href="#sensur">sensur</a> (censorship-arrangement<sup>@eng</sup>)</td>
    <td>Object</td>
    <td>"fagkode" (subject code<sup>@eng</sup>) property to indicate whether the censorship is administered centrally or locally</td>
    <td>0..1</td>
</tr>

<tr>
    <td><a href="#oppgave">oppgave</a> (examination-arrangement<sup>@eng</sup>)</td>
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
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td>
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
    <td>reference (s) to objects (of the Grep type [[opplaeringsnivaa|type_opplaeringsnivaa]]) which indicates which teaching-level(s) the subject code applies to.<br>(See also <a href="https://data.udir.no/kl06/v201906/opplaeringsnivaa">array of teaching-levels</a>)</td>
    <td>0..*</td>
</tr>

<tr>
    <td>kortform (abbreviation<sup>@eng</sup>)</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>Abbreviation of "tittel" (title<sup>@eng</sup>)</td>
    <td>1</td>
</tr>
<tr>
    <td>sist-endret (last-modified<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Timestamp</a><sup>@nob</sup></td>
    <td>Indicates when last changes were made to the data base for the subject category</td>
    <td>1</td>
</tr>

</table>

<a name="vurderingsordning"></a>
## 1.1. vurderingsordning (examination-and-assesment@eng)

###### Description
Describes assessment for pupils and / or private candidates.<br>
The array consists of a maximum of two occurrences of draw-arrangements, one for each of the "student types" 'elevtype_elev' (pupil_type_pupil<sup>@eng</sup>)  and 'elevtype_privatist' elevtype_privatist (pupil_type_private_canditate<sup>@eng</sup>).
###### Worth noting about pupil types
We only have two target groups / candidate types today; pupil and private candidate. For subject codes that have training in training establishments, the pupil must be interpreted as an "apprentice" and a private candidate as a "trainee candidate or others who do not follow a normal course". In addition, pupils in subject codes for school-based education and training for adults (subject codes with the tag "for_voksenopplaering") must be interpreted as "participant".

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
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Reference object</a></td><td>Reference to object (Grep-type 'trekkordning' (draw-arrangement<sup>@eng</sup>) (see <a href="https://data.udir.no/kl06/v201906/trekkordninger">list of occurrences</a>)) swhich indicates which draw arrangement applies to the subject code for the given target group (pupil / private candidate), according to regulations to the Education Act - § 3-26. The draw-arrangement, (<a href="https://www.udir.no/regelverkstolkninger/opplaring/eksamen/trekkordning-ved-eksamen-for-grunnskole-og-videregaende-opplaring-udir-2-2018/">see the overview on udir.no</a>).</td><td>0..1</td></tr>

<tr>
    <td>type-eksamensordning (examination-arrangement-type<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Referanseobjekt</a></td>
    <td>Referensce to object (the Grep-type examination-arrangement (see <a href="https://data.udir.no/kl06/v201906/eksamensordninger">array of occurrences</a>)) which indicates the type of examination arrangement that applies to the target group specified in the examination arrangement</td>
    <td>0..1</td>
</tr>

<tr>
    <td>vurderingsuttrykk (expression-of-assessment<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Referanseobjekt</a></td>
    <td>Reference to object of the Grep-type 'vurderingsuttrykk' (expression-of-assessment<sup>@eng</sup>) (see <a href="https://data.udir.no/kl06/v201906/vurderingsuttrykk">array of occurrences</a>)) to be conducted for the target group specified in the examination-form,  whether it should be given numerical grades or whether to use other expressions of assessment.</td>
    <td>0..1</td>
</tr>

<tr>
    <td>eksamensform-paa-vitnemaalet (examination-form-to-certificate<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Referece object</a></td>
    <td>Reference to object (of the Grep-type examination-form (see <a href="https://data.udir.no/kl06/v201906/eksamensformer">array of occurrences</a>) which indicates the form of examination to be entered on the diploma for the target group specified in the examination-arrangement.</td>
    <td>0..1</td>
</tr>

<tr><td>standpunktvurdering (overall-achievement-grades<sup>@eng</sup>)</td><td>Boolean</td><td>Boolean value if the examination-arrangement is to contain overall achievement grades.</td><td>1</td></tr>

<tr><td>halvaarsvurdering-2-benyttes-ved-inntak-til-hoeyere-trinn-VIGO<br>(half-year-assessment-2-used-for-admission-to-higher-level-in-upper-scondary-school-vigo<sup>@eng</sup>)</td><td>Boolean</td><td>Property for examination event without overall achievement grades to indicate whether mid-year assessment is used for admission to higher education in upper secondary school (<a href="http://vigo.no">vigo.no</a>).</td><td>1</td></tr>

<tr><td><a name="hoeyeste-nivaa (highest-level<sup>@eng</sup>)"></a>hoeyeste-nivaa</td><td>Boolean</td><td>Property for the examination and assessment to indicate whether it represents the highest level.</td><td>1</td></tr>
</table>

<a name="naar-kan-man-ta-eksamen"></a>
## 1.2. naar-kan-man-ta-eksamen (when-can-you-have-exams~@eng)

###### Descriptoin
Attribute for subject code to indicate the possibly first and last semester exam may occur.<br>
In our RDF / SPARQL service, the objects below are flattened / merged as follows:
- <a href="http://psi.udir.no/ontologi/kl06/naar-kan-man-ta-eksamen-foerste-semester">naar-kan-man-ta-eksamen-foerste-semester</a> with value, e.g. <a href="http://psi.udir.no/kl06/semester_hoest_2008">semester_hoest_2008</a>
- <a href="http://psi.udir.no/ontologi/kl06/naar-kan-man-ta-eksamen-foerste-semester">naar-kan-man-ta-eksamen-siste-semester</a> with value, e.g. <a href="http://psi.udir.no/kl06/semester_hoest_2008">semester_hoest_2008</a>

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
###### Descripton
Attribute for subject code to indicate the first possibly semester exam may occur.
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
    <td>Specifies the type of the current semester to be of the Grep type "[[semester|type_semester]]" (se <a href="https://data.udir.no/kl06/v201906/semester">array of occurences</a>)</td>
    <td>1</td></tr>
</table>













<a name="naar-kan-man-ta-eksamen-siste-semester"></a>
### 1.2.2 siste-semester (last-semester<sup>@eng</sup>)
###### Descripton
Attribute for subject code to indicate the last possibly semester exam may occur.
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
    <td>Specifies the type of the current semester to be of the Grep type "[[semester|type_semester]]" (se <a href="https://data.udir.no/kl06/v201906/semester">array of occurences</a>)</td>
    <td>1</td></tr>
</table>






<a name="naar-gis-det-undervisning"></a>
## 1.3. naar-gis-det-undervisning (when-the-teaching-is-or-was-administered<sup>@eng</sup>)

###### Beskrivelse 
Subject code property to indicate first and possibly last possible semester teaching can be administered.<br>
In our RDF / SPARQL service, the objects below are flattened / merged as follows:
- <a href="http://psi.udir.no/ontologi/kl06/naar-gis-det-undervisning-foerste-semester">naar-gis-det-undervisning-foerste-semester</a> with value, e.g. <a href="http://psi.udir.no/kl06/semester_hoest_2008">semester_hoest_2008</a>
- <a href="http://psi.udir.no/ontologi/kl06/naar-gis-det-undervisning-foerste-semester">naar-gis-det-undervisning-siste-semester</a> with value, e.g. <a href="http://psi.udir.no/kl06/semester_hoest_2008">semester_hoest_2008</a>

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
    <td>Property for "fagkode" (subject code<sup>@eng</sup>) to refere and describe the first possible term it can be taught.</td>
    <td>0..1</td>
</tr>

<tr>
    <td><a href="#naar-gis-det-undervisning-siste-semester">siste-semester</a> (when-the-teaching-is-or-was-administered-last-semester<sup>@eng</sup>)</td>
    <td>Reference to object</td>
    <td>Property for "fagkode" (subject code<sup>@eng</sup>) to refere and describe the last possible term it can be taught.</td>
    <td>0..1</td>
</tr>
</table>

<a name="naar-gis-det-undervisning-foerste-semester"></a>
### 1.3.1 foerste-semester (first-semster<sup>@eng</sup>)
###### Descripton
Property for "fagkode" (subject code<sup>@eng</sup>) to refere and describe the first possible semster it can be taught.
###### Attributter, foerste-semester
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
    <td>Example: "Høst 2008" ("Autumn 2008"<sup>@eng</sup></td>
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
    <td>Specifies the type of the current semester to be of the Grep type "[[semester|type_semester]]" (see <a href="https://data.udir.no/kl06/v201906/semester">array of occurrences</a>)</td>
    <td>1</td>
</tr>
</table>


### 1.3.2 siste-semester (last-semster<sup>@eng</sup>)
###### Descripton
Property for "fagkode" (subject code<sup>@eng</sup>) to refere and describe the last possible semster it can be taught.
###### Attributter, siste-semester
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
    <td>Example: "Vår 2008" ("Spring 2008"<sup>@eng</sup></td>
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
    <td>Specifies the type of the current semester to be of the Grep type "[[semester|type_semester]]" (see <a href="https://data.udir.no/kl06/v201906/semester">array of occurrences</a>)</td>
    <td>1</td>
</tr>
</table>



<a name="sensur"></a>
## 1.4 sensur (censorship-arrangement<sup>@eng</sup>)
###### Description
"fagkode" (subject code@eng) property to indicate whether the censorship is administered centrally or locally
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
    <td>Example: "Lokal" ("Locally"<sup>@eng</sup>) or "Sentral" ("Central"<sup>@eng</sup></td>
    <td>1</td>
</tr>

<tr>
    <td>uri</a></td>
    <td>URI</td>
    <td>Globally unique URL-based identifier for current censorship.<br>Either "http://psi.udir.no/kl06/sensur_lokal" or "http://psi.udir.no/kl06/sensur_sentral"</td>
    <td>1</td>
</tr>
<tr>
    <td>grep-type</a></td>
    <td>URI</td>
    <td>Specifies the type of the current censorship-arrangement to be of the Grep type"[[sensur|type_sensur]]" (no array in the API)</td>
    <td>1</td>
</tr>
</table>

<a name="oppgave"></a>
## 1.5 oppgave (examination-arrangement<sup>@eng</sup>)
###### Description
Property for "fagkode" (subject code<sup>@eng</sup>) to specify whether the exam is centrally provided, or locally provided.
###### Property, oppgave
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
    <td>Globally unique URL-based identifier for current examination-arrangement<br>either "http://psi.udir.no/kl06/oppgave_lokal" or "http://psi.udir.no/kl06/oppgave_sentral"</td>
    <td>1</td>
</tr>
<tr>
    <td>grep-type</a></td>
    <td>URI</td>
    <td>Specifies the type of the current examination-arrangement to be of the Grep type "[[oppgave|type_oppgave]]" (no array in the API)</td>
    <td>1</td>
</tr>
</table>
