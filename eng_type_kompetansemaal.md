> - This page is part of
>    - [[Mer i dybden]]<sup>@nob</sup> (more in depth)
>    - [[List of all types / classes in Grep|engListe-over-alle-typene-i-Grep]]
> - See also glossary lookup on [[kompetansemål]]<sup>@nob</sup>


<a name="kompetansemaal"></a>
# 1. kompetansemaal (competence_aim<sup>@eng</sup>)
###### Description 
digital representation in Grep of a competence aim in a curriculum according to the Knowledge Promotion (LK06)

**Note:** Technical edition in Grep of the superordinate concept [[udir:Kompetansemaal|eng_udir_Kompetansemaal]] (Grep's proposal, not technically implemented).

###### Properties, kompetansemaal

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
    <td>Globally unique identifier for the competence aim</td>
    <td>1</td>
</tr>
<tr>
    <td>kode (code<sup>@eng</sup>)</td>
    <td>String</td>
    <td>Locally unique identifier for the competence aim</td>
    <td>1</td>
</tr>
<tr>
    <td>uri</td>
    <td>URI</td>
    <td>Globally unique URL-based identifier for the competence aim</td>
    <td>1</td>
</tr>
<tr>
    <td>url-data</td>
    <td>URI</td>
    <td>Globally unique URL-based link to detailed information about the competence aim</td>
    <td>1</td>
</tr>
<tr>
    <td>tittel (title<sup>@eng</sup>)</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">language versioned regulatory text</a></td>
    <td>Title of the competence aim</td><td>1..*</td></tr>
<tr>
    <td>grep-type</td>
    <td>URI</td>
    <td>SSSpecifies the type to be "kompetansemaal"</td>
    <td>1</td>
</tr>
<tr>
    <td>status</td>
    <td>URI</td>
    <td>Indicates whether the competence aim is "publisert" (published<sup>@eng</sup>) or "utgått" ("expired"<sup>@eng</sup>)</td>
    <td>1</td>
</tr>
<tr>
    <td>sist-endret (last-modified<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Timestamp</a></td>
    <td>Indicates when changes were last made to the data basis for the competence aim</td>
    <td>1</td>
</tr>
<tr>
    <td>laereplan-referanser (curriculum references<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Reference to object(s) (of type [[laereplan|eng_type_laereplan]] (curriculum<sup>@eng</sup>)) to indicate which curriculum / curricula the competence aim belongs to</td>
    <td>1..*</td>
</tr>
</table>