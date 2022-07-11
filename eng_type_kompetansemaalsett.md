> - This page is part of
>    - [[Mer i dybden]]<sup>@nob</sup> (more in depth)
>    - [[List of all types / classes in Grep|engListe-over-alle-typene-i-Grep]]
> - See also glossary lookup on [[kompetansemålsett]]


<a name="kompetansemaalsett"></a>
# 1. kompetansemaalsett (cometence_aim_set<sup>@eng</sup>)
###### Description
A set of competence goals, grouped under main subject areas, which applies to a specified set of year-level or level, according to Kunnskapsløftet LK06.

See also [[kompetansemaalsett_lk20|eng_type_kompetansemaalsett_lk20]]

###### Properteies, kompetansemaalsett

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
    <td>Globally unique identifier for the competance aim set</td>
    <td>1</td>
</tr>
<tr>
    <td>kode (code<sup>@eng</sup>)</td>
    <td>String</td>
    <td>Lokally unique identifier for the competence aim set</td>
    <td>1</td>
</tr>
<tr>
    <td>uri</td>
    <td>URI</td>
    <td>Globally unique identifier for the competence aim set</td>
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
    <td>Title of the competence aim</td><td>1..*</td></tr>
</tr>
<tr>
    <td>grep-type</td>
    <td>URI</td>
    <td>Specifies the type to be "kompetansemaalsett"</td>
    <td>1</td>
</tr>
<tr>
    <td>etter-fag</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Reference(s) to object(s) (of the type [[opplaeringsfag|type_opplaeringsfag]]) that indicate what a group of pupils / apprentices / private candidates who are connected to this competence aim set are to be taught (acts as a bridge between the subject code and the curriculum sphere)</td>
    <td>0..*</td>
</tr>
<tr>
    <td>programfag</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Reference(s) to object(s) (of the type [[programfag|type_programfag]]) which indicates which programme subject(s) it belongs to</td>
    <td>0..*</td>
</tr>
<tr>
    <td>hovedomraader-i-kontekst-av-kompetansemaalsett (main-subject-areas-in-context-of-competence-aim-set<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Reference(s) to object(s) (of the type [[hovedomraade|type_hovedomraade]]) which indicates which main subject area(s) it contains</td>
    <td>0..*</td>
</tr>
<tr>
    <td>tilhoerer-laereplan(belongs-to-curriculum<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Reference object</a></td>
    <td>Reference to an object (of type [[laereplan|type_laereplan]])  to indicate which curriculum the competence aim set belongs to</td>
    <td>1</td>
</tr>
<tr>
    <td>maal-for-kompetansemaalene-overskrift (goal-for-the-competence-aims-headline<sup>@eng</sup>)</td><td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-23-språkversjonert-tekst">language versioned text</a></td><td>The text (language versioned) that appears as a preamble under the competence aim heading in the curriculum, and which introduces the list of competence aims that belong to the competence aim set.<br>
Example: "Mål for opplæringen er at eleven skal kunne"<sup>@nob</sup>, "The pupil is expected to be able to"<sup>@eng</sup></td>
    <td>1</td>
</tr>
<tr>
    <td>benyttes-paa-aarstrinn (used-at-year-levels<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>List of year levels to which this competence aim set applies</td>
    <td>1</td>
</tr>
<tr>
    <td>etter-aarstrinn</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of refereces</a></td>
    <td>Property for competence aim set, indicating by what year the learner will have aquired the competences described by the set.</td>
    <td>1</td>
</tr>