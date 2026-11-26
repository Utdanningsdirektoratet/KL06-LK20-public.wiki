> - This page is part of
>    - [[Mer i dybden]]<sup>@nob</sup> (more in depth)
>    - [[List of all types / classes in Grep|engListe-over-alle-typene-i-Grep]]
> - See also glossary lookup on [[kompetansemålsett]]

<a name="kompetansemaalsett_lk20"></a>
# 1. kompetansemaalsett_lk20 (competence_aim_set_lk20<sup>@eng</sup>)
###### Description 
digital representation in Grep of a set of competence aims in a curriculum according to the Knowledge Promotion (LK20)

**Note:** Technical edition in Grep of the superordinate concept [[udir:Kompetansemaalsett|eng_udir_Kompetansemaalsett]] (Grep's proposal, not technically implemented).

See also [[kompetansemaalsett|eng_type_kompetansemaalsett]] (LK06).

###### Properties, kompetansemaalsett_lk20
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
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">Regulatory text (Forskriftstekst)</a></td>
    <td>Title of the competence aim set</td><td>1</td></tr>
<tr>
    <td>kortform (short form<sup>@eng</sup>)</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>Short form of the title</td>
    <td>1..*</td>
</tr>
<tr>
    <td>grep-type</td>
    <td>URI</td>
    <td>SSSpecifies the type to be "kompetansemaalsett_lk20"</td>
    <td>1</td>
</tr>
<tr>
    <td>rekkefoelge (order<sup>@eng</sup>)</td>
    <td>Int</td>
    <td>Indicates place in the order when the competence aim set is listed in the curriculum.</td>
    <td>1</td>
</tr>

<tr>
    <td>forklaring (explanation<sup>@eng</sup>)</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>Educational text that is not part of the regulation, but written by the curriculum authors or those who manage the curriculum (currently not in use, so the array is empty)</td><td>0..*</td></tr>
<tr>
    <td>status</td>
    <td>URI</td>
    <td>Indicates whether the competence aim set is "publisert" (published) or "utgått" ("expired")</td>
    <td>1</td>
</tr>

<tr>
    <td>sist-endret (last-modified<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Timestamp</a></td><td>Indicates when changes were last made to the data basis for the competence aim set</td>
    <td>1</td></tr>

<tr>
    <td>kompetansemaal-overskrift (competence-aim-set-heading<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">Regulatory text (Forskriftstekst)</a></td><td>Chapter heading</td><td>1</td></tr>

<tr>
    <td>kompetansemaal-ingress</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">Regulatory text (Forskriftstekst)</a></td>
    <td>The text (language versioned) that appears as a preamble under the competence aim heading in the curriculum, and which introduces the list of competence aims that belong to the competence aim set.<br>
Example: "Mål for opplæringen er at eleven skal kunne"<sup>@nob</sup>, "The pupil is expected to be able to"<sup>@eng</sup></td>
    <td>1</td>
</tr>

<tr>
    <td>kompetansemaal (competence aims)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Reference(s) to objects (of type [[kompetansemaal_lk20|eng_type_kompetansemaal_lk20]]) which indicates which competence aims belong to the competence aim set</td>
    <td>1..*</td>
</tr>
<tr>
    <td><a href="#underveisvurdering">underveisvurdering (periodic-assessment<sup>@eng</sup>)</a></td>
    <td>Object</a></td>
    <td>Regulatory text for the competence aim set which describes periodic assessment</td>
    <td>1</td>
</tr>
<tr>
    <td><a href="#standpunktvurdering">standpunktvurdering</a> (overall-achievement-assessment)</td>
    <td>Object</td>
    <td>Regulatory text for the competence aim set which describes overall achievement assessment. The object exists on all competence aim sets, but <code>overskrift</code> and <code>beskrivelse</code> are <code>null</code> for those that do not have a separate section on overall achievement assessment</td>
    <td>1</td>
</tr>
<tr>
    <td>etter-fag (by subject<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Reference(s) to object(s) (of the type [[opplaeringsfag|eng_type_opplaeringsfag]]) indicating what a group of pupils / apprentices / private candidates who are connected to this competence aim set should be taught (acts as a bridge between the subject code and the curriculum sphere)</td>
    <td>1..*</td>
</tr>
<tr>
    <td>etter-aarstrinn</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of references</a></td>
    <td>Property for competence aim set, indicating by what year the learner will have acquired the competences described by the set.</td>
    <td>0..*</td>
</tr>
<tr>
    <td>benyttes-paa-aarstrinn (used-at-year-levels<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>List of year levels to which this competence aim set applies</td>
    <td>0..*</td>
</tr>
<tr>
    <td>tilhoerer-laereplan(belongs-to-curriculum<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Reference object</a></td>
    <td>Reference to an object (of type [[laereplan_lk20|eng_type_laereplan_lk20]]) to indicate which curriculum the competence aim set belongs to</td>
    <td>1</td>
</tr>
</table>


<a name="underveisvurdering"></a>
## 1.1 underveisvurdering (periodic-assessment<sup>@eng</sup>)
###### Description 
Regulatory text for the competence aim set which describes periodic assessment.

###### Properties, underveisvurdering

<table>
<tr>
    <th>Property</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>
<tr>
    <td>overskrift (heading<sup>@eng</sup>)</td>
    <td>Object with array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">language versioned regulatory text</td>
    <td>Fixed heading to competence aim set's section on periodic assessment.<br>
    Example: "Undervegsvurdering<sup>@nno</sup>", "Periodic assessment"<sup>@eng</sup></td>
    <td>1</td>
</tr>
<tr>
    <td>beskrivelse (description<sup>@eng</sup>)</td>
    <td>Object with array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">language versioned regulatory text</td>
    <td>Regulatory text with the competence aim set section on periodic assessment.</td>
    <td>1</td>
</tr>
<tr>
    <td>forklaring (explanation<sup>@eng</sup>)</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>Pedagogical text that is not part of the regulation, but written by the curriculum authors or those who manage the curriculum, related to the object</td>
    <td>0..*</td>
</tr>

</table>

<a name="standpunktvurdering"></a>
## 1.2 standpunktvurdering (overall-achievement-assessment)
###### Description
Regulatory text for the competence aim set which describes overall achievement assessment.

###### Properties, standpunktvurdering

<table>
<tr>
    <th>Property</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>
<tr>
    <td>overskrift (heading)</td>
    <td>Object with array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">language versioned regulatory text</a></td>
    <td>Fixed heading for the competence aim set's section on overall achievement assessment.<br>
    Example: "Standpunktvurdering"</td>
    <td>0..1</td>
</tr>
<tr>
    <td>beskrivelse (description)</td>
    <td>Object with array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">language versioned regulatory text</a></td>
    <td>Regulatory text with the competence aim set's section on overall achievement assessment.</td>
    <td>0..1</td>
</tr>
<tr>
    <td>forklaring (explanation)</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>Pedagogical text that is not part of the regulation, but written by the curriculum authors or those who manage the curriculum, related to the object</td>
    <td>0..*</td>
</tr>
</table>
