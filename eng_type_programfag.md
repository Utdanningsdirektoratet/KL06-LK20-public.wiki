> - This page is part of
>    - [[Mer i dybden]]<sup>@nob</sup> (more in depth)
>    - [[List of all types / classes in Grep|engListe-over-alle-typene-i-Grep]]
> - Norwegian version: [[programfag|type_programfag]]
> - See also glossary lookup on [[programfag]]<sup>@nob</sup>

<!-- <br>&#128679; &#128679; &#128679; This page is not finished...  &#128679; &#128679; &#128679;
-->

<a name="programfag"></a>
# 1. programfag | programme-subject<sup>@eng</sup>
###### Description
academic part of a curriculum (LK06) that describes one of several subjects in the curriculum, used instead of main areas

**Note:** No LK06 curriculum has both programme subjects and main areas: 179 of 594 have a programme subject chapter ("Beskrivelse av programfagene"), and the other 415 have main areas. A curriculum with programme subjects typically has two to three (e.g. "Nyanlegg" and "Drift og vedlikehold" in ADI2-01). The type has 454 instances.

Note that a programme subject can have underlying main areas.

Instances of this grep-type: see the <a href="https://data.udir.no/kl06/v201906/programfag">json array</a>.

###### Properties, programfag

<table>
<tr><th>Property</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>
<tr>
    <td>id</td>
    <td>UUID</td>
    <td>Globally unique identifier for the programme subject</td>
    <td>1</td>
</tr>
<tr>
    <td>kode</td>
    <td>String</td>
    <td>Locally unique identifier for the programme subject</td>
    <td>1</td>
</tr>
<tr>
    <td>uri</td>
    <td>URI</td>
    <td>Globally unique URL-based identifier for the programme subject</td>
    <td>1</td>
</tr>
<tr>
    <td>url-data</td>
    <td>URI</td>
    <td>Unique URL-based link to detailed information about the programme subject</td>
    <td>1</td>
</tr>
<tr>
    <td>tittel</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>The programme subject's title</td>
    <td>1..*</td>
</tr>
<tr>
    <td>grep-type</td>
    <td>URI</td>
    <td>Specifies the type to be "programme subject"</td>
    <td>1</td>
</tr>
<tr>
    <td>beskrivelse</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>Description of the programme subject if it has no underlying main areas</td>
    <td>0..*</td>
</tr>
<tr>
    <td><a href="underliggende-hovedomraader">underliggende-hovedomraader</a></td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Reference(s) to objects (of type [[hovedomraade|eng_type_hovedomraade]]) to indicate underlying main areas</td>
    <td>0..*</td>
</tr>
</table>

<a name="underliggende-hovedomraader"></a>
## 1.1 underliggende-hovedomraader
###### Description
Reference(s) to the main areas that belong under the programme subject.

###### Properties, underliggende-hovedomraader
<table>
<tr><th>Property</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>
<tr>
    <td>rekkefoelge</td>
    <td>Int</td>
    <td>Property that indicates the order when the main area is listed together with others</td>
    <td>1</td>
</tr>
<tr>
    <td>kode</td>
    <td>String</td>
    <td>Locally unique identifier for the main area</td>
    <td>1</td>
</tr>
<tr>
    <td>uri</td>
    <td>URI</td>
    <td>Globally unique URL-based identifier for the main area</td>
    <td>1</td>
</tr>
<tr>
    <td>url-data</td>
    <td>URI</td>
    <td>Unique URL-based link to detailed information about the main area</td>
    <td>1</td>
</tr>
<tr>
    <td>tittel</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>The main area's title</td>
    <td>1..*</td>
</tr>
<tr>
    <td><a href="gyldighet">gyldighet</a></td>
    <td>Object</td>
    <td>Indicates validity information for the reference to the main area</td>
    <td>1</td>
</tr>
<tr>
    <td>id</td>
    <td>UUID</td>
    <td>Globally unique identifier for the main area</td>
    <td>1</td>
</tr>
<tr>
    <td>grep-type</td>
    <td>URI</td>
    <td>Specifies the type to be "hovedomraade"</td>
    <td>1</td>
</tr>
<tr>
    <td>status</td>
    <td>URI</td>
    <td>Indicates whether the main area is "publisert" (published) or "utgått" (expired)</td>
    <td>1</td>
</tr>
</table>

<a name="gyldighet"></a>
### 1.1.1. gyldighet
###### Description
Property for the reference to the main area to indicate when it is valid.

###### Properties, gyldighet
<table>
<tr>
    <th>Property</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>
<tr>
    <td><a href="gyldig-fra">gyldig-fra</a></td>
    <td>Object</td>
    <td><a href="wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">timestamp</a></td>
    <td>1</td>
</tr>
<tr>
    <td><a href="gyldig-til">gyldig-til</a></td>
    <td>Object</td>
    <td><a href="wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">timestamp</a></td>
    <td>1</td>
</tr>
</table>