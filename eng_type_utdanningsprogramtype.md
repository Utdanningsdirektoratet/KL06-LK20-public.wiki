> - This page is part of
>    - [[Mer i dybden]]<sup>@nob</sup> (more in depth)
>    - [[List of all types / classes in Grep|engListe-over-alle-typene-i-Grep]]
> - Norwegian version: [[utdanningsprogramtype|type_utdanningsprogramtype]]
> - See also glossary lookup on [[utdanningsprogramtype]]<sup>@nob</sup>

<a name="utdanningsprogramtype"></a>
# 1. utdanningsprogramtype | education-programme-type<sup>@eng</sup>
###### Description
category of education programme: programme for general studies or vocational education programme

Instances of this grep-type: see the <a href="https://data.udir.no/kl06/v201906/utdanningsprogramtype">json array</a>.

###### Properties, utdanningsprogramtype

<table>
<tr><th>Property</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>

<tr><td>id</td>
    <td>UUID</td>
    <td>Globally unique identifier for the education programme type</td>
    <td>1</td>
</tr>
<tr><td>kode</td>
    <td>String</td>
    <td>Locally unique identifier for the education programme type</td>
    <td>1</td>
</tr>
<tr><td>uri</td>
    <td>URI</td>
    <td>Unique URL-based identifier for the education programme type</td>
    <td>1</td>
</tr>
<tr><td>url-data</td>
    <td>URI</td>
    <td>Unique URL-based link to detailed information about the education programme type</td>
    <td>1</td>
</tr>
<tr><td>beskrivelse</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>The education programme type's title</td>
    <td>1..*</td>
</tr>
<tr><td>kortform</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>Short form of title</td>
    <td>0..*</td>
</tr>
<tr><td>grep-type</td>
    <td>URI</td>
    <td>Specifies the type to be "education programme type"</td>
    <td>1</td>
</tr>
<tr><td>sist-endret</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Timestamp</a></td>
    <td>Indicates when changes were last made to the data basis for the education programme type</td>
    <td>1</td>
</tr>

<tr><td>gyldig-fra</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Timestamp</a></td><td>Property for the education programme type to indicate from which date it is valid</td><td>0..1</td></tr>

<tr><td>gyldig-til</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Timestamp</a></td><td>Property for the education programme type to indicate the last date it is valid</td><td>0..1</td></tr>

<tr>
    <td>rekkefoelge</td>
    <td>Int</td>
    <td>Indicates position in the order when the element is listed together with others of the same type</td>
    <td>1</td>
</tr>
<tr>
    <td>status</td>
    <td>URI</td>
    <td>Indicates whether the education programme type is "publisert" (published) or "utgått" (expired)</td>
    <td>1</td>
</tr>
</table>