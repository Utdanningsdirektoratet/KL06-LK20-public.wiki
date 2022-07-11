> - Denne siden er en del av 
>    - [[Mer i dybden]]
>    - [[Liste over alle typene i Grep]]
> - Se også ordliste-oppslag på [[hovedområde]] (main-subject-area<sup>@eng</sup>)


<a name="hovedomraade"></a>
# 1. hovedomraade (main-subject-area<sup>@eng</sup>)
###### Description
Subset of curriculum (LK06) for division of the academic content into logical blocks..

Legg merke til at denne typen ikke har egenskapen 'status', siden statusen følger tilhørende læreplans status. Vi har i REST heller ikke baklengs-referanse til tilhørende læreplan. Ta heller utgangspunkt i læreplanens referanse til de ulike hovedområdene (dette kan løses enkelt gjennom SPARQL-spørringer, f.eks som i <a href="https://sparql-data.udir.no/sparql?name=&infer=true&sameAs=true&query=PREFIX%20u%3A%20%3Chttp%3A%2F%2Fpsi.udir.no%2Fontologi%2Fkl06%2F%3E%0APREFIX%20d%3A%20%3Chttp%3A%2F%2Fpsi.udir.no%2Fkl06%2F%3E%0Aselect%20*%20where%20%7B%20%0A%09d%3AHO1520%20%5Eu%3Ahovedomraader-i-kontekst-av-kompetansemaalsett%2Fu%3Atilhoerer-laereplan%20%3Fcurriculum%0A%7D%20limit%20100%20%0A%23%20Explanation%3A%0A%23%20%5E%20%3D%20denotes%20the%20inverse%20path%2C%20i.e.%20from%20object%20to%20subject%2C%20thus%2C%20it's%20equivalent%20to%0A%23%20%2F%20%3D%20punctuation%20for%20for%20property%20path%0A%23%20d%3AHO1520%20%3D%20psi%20to%20a%20given%20main-subject%20area%20(you%20can%20replace%20this%20with%20a%20variable%20in%20your%20system%0A%23%20hovedomraader-i-kontekst-av-kompetansemaalsett%20%3D%20main-subject-area-in-context-of-comtetence-aim-set%0A%23%20tilhoerer-laereplan%20%3D%20belongs-to-curriculum)">this query</a>)

###### Properties, hovedomraade

<table>
<table>
<tr><th>Proprty</th>
    <th>Type</th>
    <th>Description</th>
    <th>Multiplicity</th>
</tr>
    <td>id</td>
    <td>UUID</td>
    <td>>Globally unique identifier for the main-subject area</td>
    <td>1</td>
</tr>
<tr>
<td>kode</td>
    <td>String</td>
    <td>Lokally unique identifier for the main-subject area</td>
    <td>1</td></tr>
<tr>
<td>uri</td>
    <td>URI</td>
    <td>Globally unique URL-based unique identifier for the main-subject area</td>
    <td>1</td>
</tr>
<tr>
    <td>url-data</td>
    <td>URI</td>
    <td>Globally unique URL-based link to detailed information about the main-subject area</td>
    <td>1</td>
</tr>
<tr>
    <td>tittel (title<sup>@eng</sup>)</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>Title of the main-subject area</td>
    <td>1..*</td>
</tr>
<tr>
    <td>grep-type</td>
    <td>URI</td>
    <td>Specifies the type to be "hovedomraade"</td>
    <td>1</td></tr>
<tr>
    <td>beskrivelse (description<sup>@eng</sup>)</td>
    <td>Array of <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">language versioned text</a></td>
    <td>Description of the main-subject area</td>
    <td>1..*</td></tr>
<tr>
    <td>underliggende-hovedomraader (underlying main-subject area<sup>@eng</sup>)</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array of reference objects</a></td>
    <td>Array of any main-subject areas below this hierarchical (in use exceptionally).<br>
    Follows the usual reference method, but also has an order statement to indicate where in the order the referenced main-subject area is in relation to the others in the array.
    </td>
    <td>0..*</td>
</tr>
</table>