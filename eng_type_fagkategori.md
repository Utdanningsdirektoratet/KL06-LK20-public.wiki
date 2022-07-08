> - This page is part of
>    - [[Mer i dybden]]<sup>@nob</sup> (more in depth)
>    - [[List of all types / classes in Grep|engListe-over-alle-typene-i-Grep]]
> - See also glossary lookup on [[fagkategori]]

<a name="fagkategori"></a>
# 1. fagkategori | subject-category<sup>@eng</sup>
###### Description 
Parent grouping of "opplaeringsfag" (teaching subjects) in academic content categories for statistical purposes.

Instances of this grep-type: <a href="https://data.udir.no/kl06/v201906/fagkategorier">https://data.udir.no/kl06/v201906/fagkategorier</a>.

###### Properties, fagkategori

<table>
<tr><th>Proprty</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>

<tr><td>id</td>
    <td>UUID</td>
    <td>Globally unique identifier for the subject category</td>
    <td>1</td>
</tr>
</tr>
<tr><td>kode (code<sup>@eng</sup>)</td>
    <td>String</td>
    <td>Lokally unique identifier for the subject category</td>
    <td>1</td>
</tr>
</tr>
<tr><td>url-data</td>
    <td>URI</td>
    <td>Unique URL-based link to detailed information about the subject category</td>
    <td>1</td>
</tr>
</tr>
<tr><td>tittel (title<sup>@eng</sup>)</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a><sup>@nob</sup></td>
    <td>Title of the subject category</td>
    <td>1..*</td>
</tr>
</tr>
<tr><td>grep-type</td>
    <td>URI</td>
    <td>Specifies the type to be "fagkategori"</td>
    <td>1</td>
</tr>
</tr>
<tr><td>status</td>
    <td>URI</td>
    <td>Indicates whether the subject category is "publisert" (published<sup>@eng</sup>) or "utgått" ("expired"<sup>@eng</sup>)</td>
    <td>1</td>
</tr>
</tr>
<tr>
    <td>sist-endret (last-modified<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Timestamp</a><sup>@nob</sup></td>
    <td>Indicates when last changes were made to the data base for the subject category</td>
    <td>1</td>
</tr>
</table>