> - This page is part of
>    - [[Mer i dybden]]<sup>@nob</sup> (more in depth)
>    - [[List of all types / classes in Grep|engListe-over-alle-typene-i-Grep]]
> - See also glossary lookup on [[grunnleggende ferdigheter]]<sup>@nob</sup>

<a name="grunnleggende_ferdighet_lk20"></a>
# 1. grunnleggende_ferdighet_lk20
###### Description 
Type of element that describes each of the five skills oral skills, writing, numeracy, oral skills and digital skills (occurs in the individual curricula where they are considered most relevant to the subject, and has its own subject-specific description).

Occurrences of this Grep type: See <a href="https://data.udir.no/kl06/v201906/grunnleggende-ferdigheter-lk20">json-array</a>.

###### Properties, grunnleggende_ferdighet_lk20

<table>
<table>
<tr>
    <th>Proprty</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>
<tr>
    <td>lenke-til-beskrivelse (link-to-description<sup>@eng</sup>)</td>
    <td>URI</td>
    <td>URL for official description of the basic skill (not currently in use)</td>
    <td>1</td>
</tr>
<tr>
    <td>rekkefoelge (order<sup>@eng</sup>)</td>
    <td>Int</td>
    <td>What order it is in when listed along with other basic skills</td>
    <td>1</td>
</tr>
<tr>
    <td>id</td>
    <td>UUID</td>
    <td>Globally unique identifier for the basic skill</td>
    <td>1</td>
</tr>
</tr>
<tr><td>kode</td>
    <td>String</td>
    <td>Locally unique identifier for the basic skill</td>
    <td>1</td>
</tr>
</tr>
<tr><td>url-data</td>
    <td>URI</td>
    <td>Globally unique URL-based link to detailed basic skill information</td>
    <td>1</td>
</tr>
</tr>
<tr><td>tittel (title<sup>@eng</sup>)</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>The title of the basic skill</td>
    <td>1..*</td>
</tr>
</tr>
<tr><td>grep-type</td>
    <td>URI</td>
    <td>Specifies the type to be "grunnleggende_ferdighet_lk20"</td>
    <td>1</td>
</tr>
</tr>
<tr>
    <td>status</td>
    <td>URI</td>
    <td>Indicates whether the basic skill is "publisert" (published<sup>@eng</sup>) or "utgått" ("expired"<sup>@eng</sup>)</td>
    <td>1</td>
</tr>
<tr>
    <td>sist-endret (last-modified<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Timestamp</a><sup>@nob</sup></td>
    <td>Indicates when last changes were made to the data basis for the basic skill</td>
    <td>1</td>
</tr>
</table>