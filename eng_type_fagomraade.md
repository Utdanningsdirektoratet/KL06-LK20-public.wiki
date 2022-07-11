> - This page is part of
>    - [[Mer i dybden]]<sup>@nob</sup> (more in depth)
>    - [[List of all types / classes in Grep|engListe-over-alle-typene-i-Grep]]
> - See also glossary lookup on [[fagomraade]]<sup>@nob</sup> (subject-categoty<sup>@eng</sup>)

<a name="fagomraade"></a>
# 1. fagomraade (subject-area<sup>@eng</sup>)
###### Description
Grouping of training subjects into subject content categories hierarchical under subject categories (see [[fagkategori|type_fagkategori]]) for statistical use..

Occurrences of this Grep-type: See <a href="https://data.udir.no/kl06/v201906/fagomraader">json-array</a>.

###### Properties, fagkategori

<table>
<tr><th>Property</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>

<tr>
    <td>id</td>
    <td>UUID</td>
    <td>Unique identifier for the subject area</td>
    <td>1</td>
</tr>
<tr>
    <td>kode (code<sup>@eng</sup>)</td>
    <td>String</td>
    <td>Lokally unique identifier for the subject area</td>
    <td>1</td>
</tr>
<tr>
    <td>url-data</td>
    <td>URI</td>
    <td>Unique URL-based link to detailed information about the subject area</td>
    <td>1</td>
</tr>
<tr>
    <td>tittel (title<sup>@eng</sup>)</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a><sup>@nob</sup></td>
    <td>Title of the subject area</td>
    <td>1..*</td>
</tr>
<tr>
    <td>grep-type</td>
    <td>URI</td>
    <td>Specifies the type to be "fagomraade" (subject area<sup>@eng</sup>)</td>
    <td>1</td>
</tr>

<tr>
    <td>status</td>
    <td>URI</td>
    <td>Indicates whether the subject code is "publisert" (published<sup>@eng</sup>) or "utgått" ("expired"<sup>@eng</sup>)</td>
    <td>1</td>
</tr>
</tr>
<tr>
    <td>sist-endret (last-modified<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Timestamp</a><sup>@nob</sup></td>
    <td>Indicates when last changes were made to the data basis for the subject area</td>
    <td>1</td>
</tr>
<tr>
    <td>fagkategori (subject category<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Reference to objects (of the Grep type [[fagkategori|type_fagkategori]] (subject-category<sup>@eng</sup>)) which hierarchically indicates an overarching subject category</td>
    <td>0..*</td>
</tr>

</table>