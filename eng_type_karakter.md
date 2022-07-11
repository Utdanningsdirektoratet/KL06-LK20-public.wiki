> - This page is part of
>    - [[Mer i dybden]]<sup>@nob</sup> (more in depth)
>    - [[List of all types / classes in Grep|engListe-over-alle-typene-i-Grep]]
> - See also glossary lookup on [[karakter]]


<a name="karakter"></a>
# 1. karakter (grade-expression<sup>@eng</sup>)
###### Description
Grep type used by other systems such as authority register (but not Grep itself) to indicate legal grade expressions in documentation (diplomas, etc.), e.g. "PASSED", "FIVE", "NOT PASSED".

###### Properties, karakter

<table>
<tr><th>Proprty</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>
<tr>
    <td>id</td>
    <td>UUID</td>
    <td>Globally unique identifier for the grade expression</td>
    <td>1</td>
</tr>
<tr>
    <td>kode</td>
    <td>String</td>
    <td>Locally unique identifier for the grade expression</td>
    <td>1</td>
</tr>
<tr>
    <td>uri</td>
    <td>URI</td>
    <td>Globally URL based unique identifier for the grade expression</td>
    <td>1</td>
</tr>
<tr>
    <td>url-data</td>
    <td>URI</td>
    <td>Globally unique URL-based link to detailed information about the grade expression</td>
    <td>1</td>
</tr>
<tr>
    <td>tittel</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>The title of the grade expression</td>
    <td>1..*</td>
</tr>
<tr>
    <td>grep-type</td>
    <td>URI</td>
    <td>Specifies the type to be "karakter"</td>
    <td>1</td>
</tr>
<tr>
    <td>kortform (short form<sup>@eng</sup>)</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>The short form of the grade expression's title</td>
    <td>1..*</td>
</tr>
</table>
