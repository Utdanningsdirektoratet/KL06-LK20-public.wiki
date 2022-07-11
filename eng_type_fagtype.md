> - Denne siden er en del av 
>    - [[Mer i dybden]]
>    - [[Liste over alle typene i Grep]]
> - Se også ordliste-oppslag på [[fagtype]]<sup>@nob</sup>

<a name="fagtype"></a>
# 1. Fagtype (Subject type<sup>@eng</sup>)
###### Description
Grep type used for grouping subjects by <a href="https://sokeresultat.udir.no/?query=udir-1"><i>Circular Udir-1-[a given year]</a></i>.<br>
<a href="https://data.udir.no/kl06/v201906/fagtyper">List of subject types</a>:
- Felles programfag (Common programme subjects<sup>@eng</sup>)
- Fellesfag (Common core subjects<sup>@eng</sup>)
- Grunnskolefag (Primary school subject<sup>@eng</sup>)
- Individuell opplæringsplan (Individual subject curriculum<sup>@eng</sup>)
- Prosjekt til fordypning (In-depth study project<sup>@eng</sup>)
- Uspesifisert programfag (Unspecified programme subject<sup>@eng</sup>)
- Valgfag (Elective subject<sup>@eng</sup>)
- Valgfritt programfag (Elective programme subject<sup>@eng</sup>)
- Yrkesfaglig fordypning (Vocational specialization<sup>@eng</sup>)


###### Prpoerties, fagtype

<table>
<tr><th>Proprty</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>
<tr><td>id</td>
    <td>URI</td>
    <td>Globally unique identifier for the subject type</td>
    <td>1</td>
</tr>
</tr>
<tr><td>kode</td>
    <td>String</td>
    <td>Lokally unique identifier for the subject type</td>
    <td>1</td>
</tr>
</tr>
<tr><td>url-data</td>
    <td>URI</td>
    <td>Unique URL-based link to detailed information about the subject type</td>
    <td>1</td>
</tr>
</tr>
<tr><td>tittel</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>Title of the subject subject type</td>
    <td>1..*</td>
</tr>
</tr>
<tr><td>grep-type</td>
    <td>URI</td>
    <td>Specifies the type to be "fagtype" (subject type<sup>@eng</sup>)</td>
    <td>1</td>
</tr>
</tr>
<tr>
    <td>status</td>
    <td>URI</td>
    <td>Indicates whether the subject type is "publisert" (published<sup>@eng</sup>) or "utgått" ("expired"<sup>@eng</sup>)</td>
    <td>1</td>
</tr>
</tr>
<tr><td>opplaeringsnivaa (teaching-level<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Reference object</a></td>
    <td>Reference to object (of type [[opplaeringsnivaa|type_opplaeringsnivaa]]) which indicates in which level of education the subject type applies</td>
    <td>0..*</td>
</tr>
</tr>
<tr><td>rekkefoelge (order<sup>@eng</sup>)</td>
    <td>Int</td>
    <td>Specifies where in the row the element is to be listed together with the other subject types</td>
    <td>1</td>
</tr>
<tr>
    <td>kortform</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>Kortform av tittel</td>
    <td>0..1</td>
</tr>
</table>