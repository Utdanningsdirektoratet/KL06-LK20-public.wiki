> - This page is part of
>    - [[Mer i dybden]]<sup>@nob</sup> (more in depth)
>    - [[List of all types / classes in Grep|engListe-over-alle-typene-i-Grep]]
> - See also glossary lookup on [[kompetansemålsett]]


<a name="kompetansemaalsett"></a>
# 1. kompetansemaalsett (competence_aim_set<sup>@eng</sup>)
###### Description
digital representation in Grep of a set of competence aims in a curriculum according to the Knowledge Promotion (LK06)

**Note:** Technical edition in Grep of the superordinate concept [[udir:Kompetansemaalsett|eng_udir_Kompetansemaalsett]] (Grep's proposal, not technically implemented). In LK06 the competence aims in a set are grouped under main areas.

See also [[kompetansemaalsett_lk20|eng_type_kompetansemaalsett_lk20]]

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
