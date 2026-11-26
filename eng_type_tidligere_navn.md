> - This page is part of
>    - [[Mer i dybden]]<sup>@nob</sup> (more in depth)
>    - [[List of all types / classes in Grep|engListe-over-alle-typene-i-Grep]]
> - Omtalt i en av sakene under <a href="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/wiki/Tidligere-navn-på-utdanningsprogram%2C-programområder-og-merknader-%28og-evt.-senere-utvidelser-anvendelser%29">"Videreutvikling"</a>

<!-- <br>&#128679; &#128679; &#128679; This page is not finished...  &#128679; &#128679; &#128679;
-->

<a name="tidligere_navn"></a>
# 1. tidligere_navn | previous-name<sup>@eng</sup>
###### Description
information about the previous title, name or wording of an education programme, programme area or note, with the period it applied and a reference to the object that applies today

Instances of this grep-type: see the <a href="https://data.udir.no/kl06/v201906/tidligere-navn">json array</a>.

###### Properties, tidligere_navn

<table>
<tr><th>Property</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>
<tr>
    <td>id</td>
    <td>UUID</td>
    <td>Globally unique identifier for the previous name</td>
    <td>1</td>
</tr>
<tr>
    <td>kode</td>
    <td>String</td>
    <td>Locally unique identifier for the previous name</td>
    <td>1</td>
</tr>
<tr>
    <td>uri</td>
    <td>URI</td>
    <td>Globally unique URL-based identifier for the previous name</td>
    <td>1</td>
</tr>
<tr>
    <td>url-data</td>
    <td>URI</td>
    <td>Unique URL-based link to detailed information about the previous name</td>
    <td>1</td>
</tr>
<tr>
    <td>tittel</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>The previous name's title</td>
    <td>1..*</td>
</tr>
<tr>
    <td>grep-type</td>
    <td>URI</td>
    <td>Specifies the type to be "previous name"</td>
    <td>1</td>
</tr>
<tr>
    <td>status</td>
    <td>URI</td>
    <td>Indicates whether the semester is "publisert" (published) or "utgått" (expired)</td>
    <td>1</td>
</tr>
<tr>
    <td>sist-endret</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Timestamp</a></td><td>Indicates when changes were last made to the data basis for the previous name</td>
    <td>1</td>
</tr>
<tr>
    <td>tidligere-navn-for</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Reference object</a></td>
    <td>Reference to object of type [[utdanningsprogram|eng_type_utdanningsprogram]], [[programomraade|eng_type_programomraade]] or [[merknad|eng_type_merknad]] that this is the previous name of</td>
    <td>1</td>
</tr>
</table>