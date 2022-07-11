> - This page is part of
>    - [[Mer i dybden]]<sup>@nob</sup> (more in depth)
>    - [[List of all types / classes in Grep|engListe-over-alle-typene-i-Grep]]
> - See also glossary lookup on [[kompetansemål]]


<a name="kompetansemaal_lk20"></a>
# 1. kompetansemaal_lk20 (competence_aim_lk20<sup>@eng</sup>)
###### Description
Element (for curricula in LK20) that indicates a subset of the competence a pupil / apprentice / trainee candidate / participant must have acquired after completing training at a given level / level.

###### Properties, kompetansemaal

<table>
<tr>
     <th>Proprty</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>
<tr>
    <td>rekkefoelge (order<sup>@eng</sup>)</td>
    <td>Int</td>
    <td>Property that indicates where in the series of other competence aims in the same competence aim set this is to be listed</td>
    <td>1</td>
</tr>
<tr>
    <td>tilknyttede-tverrfaglige-temaer (associated-interdisciplinary_topic)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Reference to object(s) (of type [[tverrfaglig_tema_lk20|eng_type_tverrfaglig_tema_lk20]]) to indicate which interdisciplinary topic(s) the competence aim can be seen in the light of. The reference objects also (possibly) include the property 'explanation' which is a pedagogical explanation of the connection. The interdisciplinary topic can have its own explanation for the element itself<br>
    <strong>NB:</strong><br>Not a part of the regulation, but a pedagogical reading aid, developed by the curriculum authors or those who manage the curriculum.</td>
    <td>0..*</td>
</tr>
<tr>
    <td>tilknyttede-kjerneelementer (assosiated-core-elements)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Reference to object(s) (of type [[kjerneelement_lk20|type_kjerneelement_lk20]]) to indicate which core element (s) the competence goal can be seen in the light of. The reference objects also include (possibly) the property 'explanation' which is a pedagogical explanation of the link. The interdisciplinary theme can have its own explanation for the element itself.<br>
    <strong>NB:</strong><br>Not a part of the regulation, but a pedagogical reading aid, developed by the curriculum authors or those who manage the curriculum.</td>
    <td>0..*</td>
</tr>
<tr>
    <td>tilknyttede-verb (associated-verb<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Reference to object(s) (of type [[verb_lk20|type_verb_lk20]])to indicate which verb (s) the competence aim can be seen in the light of.<br>
    <strong>NB:</strong><br>Not a part of the regulation, but a pedagogical reading aid, developed by the curriculum authors or those who manage the curriculum.</td>
    <td>0..*</td>
</tr>
<tr>
    <td>bygger-paa (is_based_on<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Reference to object(s) (of type [[kompetansemaal_lk20|type_kompetansemaal_lk20]]) to show the progression between competence aims (in another (former) competence aim set, either in the same curriculum, or another curriculum in an earlier year level).<br>
    <strong>NB:</strong><br>Not a part of the regulation, but a pedagogical reading aid, developed by the curriculum authors or those who manage the curriculum.</td>
    <td>0..*</td>
</tr>
<tr>
    <td>samme-som (same-as<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td>
    <td>Currently not in use. We are awaiting a solution for its use in connection with the revision of curricula (LK20)</td>
    <td>0..*</td>
</tr>
<tr>
    <td>tilhoerer-kompetansemaalsett ()belongs-to-ompetence-aim-set<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Reference object</a></td>
    <td>Reference to one object (of type[[kompetansemaalsett_lk20|type_kompetansemaalsett_lk20]]) to indicate which competence aim set the competence aim belongs to</td>
    <td>1</td>
</tr>
<tr>
    <td>tilhoerer-laereplan (belongs-to-curriculum<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Reference object</a></td>
    <td>Reference to an object (of type [[laereplan_lk20|type_laereplan_lk20]]) to indicate which curriculum the competence aim belongs to</td>
    <td>1</td>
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
    <td>Globally unique URL-based identifier for the competency aim</td>
    <td>1</td>
</tr>
<tr>
    <td>url-data</td>
    <td>URI</td>
    <td>Globally unique URL-based link to detailed information about the competence aim</td>
    <td>1</td>
</tr>
<tr>
    <td>tittel</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">language versioned regulatory text</a></td>
    <td>Tittel på kompetansemålet</td><td>1..*</td></tr>
<tr>
<tr>
    <td>grep-type</td>
    <td>URI</td>
    <td>Specifies the type to be "kompetansemaal"</td>
    <td>1</td>
</tr>
<tr>
    <td>forklaring (explanation<sup>@eng</sup>)</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>Pedagogical text for the competence aim that is not part of the regulations, but written by the curriculum authors or those who manage the curriculum</td><td>0..*</td></tr>
<tr>
    <td>status</td>
    <td>URI</td>
    <td>Indicates whether the cometende aim is "publisert" (published@eng) or "utgått" ("expired"@eng)
</tr>
<tr>
    <td>sist-endret (last-modified<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Timestamp</a></td>
    <td>Indicates when last changes were made to the data basis for the competence goal</td>
    <td>1</td>
</tr>
</table>