> - This page is part of
>    - [[Mer i dybden]]<sup>@nob</sup> (more in depth)
>    - [[List of all types / classes in Grep|engListe-over-alle-typene-i-Grep]]
> - Norwegian version: [[vurderingsuttrykk|type_vurderingsuttrykk]]
> - See also glossary lookup on [[vurderingsuttrykk]]<sup>@nob</sup>

<a name="vurderingsuttrykk"></a>
# 1. vurderingsuttrykk | expression-of-assessment<sup>@eng</sup>
###### Description
form of expression for assessment in a subject: numerical grade or other expression

**Note:** Examples: passed/not passed, approved/not approved, participated, goal attainment.

Instances of this grep-type: see the <a href="https://data.udir.no/kl06/v201906/vurderingsuttrykk">json array</a>.

###### Properties, vurderingsuttrykk

<table>
<tr><th>Property</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>

<tr><td>id</td>
    <td>UUID</td>
    <td>Globally unique identifier for the expression of assessment</td>
    <td>1</td>
</tr>
<tr><td>kode</td>
    <td>String</td>
    <td>Locally unique identifier for the expression of assessment</td>
    <td>1</td>
</tr>
<tr><td>uri</td>
    <td>URI</td>
    <td>Unique URL-based identifier for the expression of assessment</td>
    <td>1</td>
</tr>
<tr><td>url-data</td>
    <td>URI</td>
    <td>Unique URL-based link to detailed information about the expression of assessment</td>
    <td>1</td>
</tr>
<tr><td>tittel</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>The expression of assessment's title</td>
    <td>1..*</td>
</tr>
<tr><td>grep-type</td>
    <td>URI</td>
    <td>Specifies the type to be "expression of assessment"</td>
    <td>1</td>
</tr>
<tr><td>status</td>
    <td>URI</td>
    <td>Indicates whether the expression of assessment is "publisert" (published) or "utgått" (expired)</td>
    <td>1</td>
</tr>
<tr><td>sist-endret</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Timestamp</a></td>
    <td>Indicates when changes were last made to the data basis for the expression of assessment</td>
    <td>1</td>
</tr>
<tr><td>kortform</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>Short form of title (currently not in use, so the array is empty)</td>
    <td>0..*</td>
</tr>
<tr><td>gyldig-fra</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Timestamp</a></td>
    <td>Property for expression of assessment to indicate from which date it is valid</td>
    <td>0..1</td>
</tr>
<tr><td>gyldig-til</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Timestamp</a></td>
    <td>Property for expression of assessment to indicate the last date it is valid</td>
    <td>0..1</td>
</tr>
<tr><td>rekkefoelge</td>
    <td>Int</td>
    <td>Indicates position in the order when the element is listed together with others of the same type</td>
    <td>1</td>
</tr>
<tr><td>tillatte-uttrykk</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Reference(s) to objects (of type [[karakter|eng_type_karakter]]) indicating which grade expressions can be used for this expression of assessment (see [[GREPF-2074]]). Editorially the property is prepared for several expressions of assessment, but so far only one has values (<code>vurderingsuttrykk_maaloppnaaelse</code>: low, medium and high goal attainment). The others have an empty array</td>
    <td>0..*</td>
</tr>
</table>