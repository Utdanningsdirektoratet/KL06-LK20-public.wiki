> - Denne siden er en del av 
>    - [[Mer i dybden]]
>    - [[Liste over alle typene i Grep]]
> - Se også ordliste-oppslag på [[eksamensordning]]

<a name="eksamensordning"></a>
# 1. eksamensordning
###### Beskrivelse 
Element for å angi hva slags eksamensordning som gjelder for elever og privatister.

Forekomster av denne grep-typen: Se <a href="https://data.udir.no/kl06/v201906/eksamensordninger">json-array</a>.

###### Attributter, fagkategori

<table>
<tr><th>Attributt</th>
    <th>Type</th>
    <th>Beskrivelse</th>
    <th>Multiplisistet</th>
</tr>

<tr><td>id</td>
    <td>UUID</td>
    <td>Globalt unik identifikator for eksamensordningen</td>
    <td>1</td>
</tr>
</tr>
<tr><td>kode</td>
    <td>String</td>
    <td>Lokalt unik identifikator for eksamensordningen</td>
    <td>1</td>
</tr>
</tr>
<tr><td>uri</td>
    <td>URI</td>
    <td>Unik URL-basert identifikator for eksamensordningen</td>
    <td>1</td>
</tr>
<tr><td>url-data</td>
    <td>URI</td>
    <td>Unik URL-basert lenke til detaljert informasjon om eksamensordningen</td>
    <td>1</td>
</tr>
</tr>
<tr><td>tittel</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>eksamensordningens tittel</td>
    <td>1..*</td>
</tr>
</tr>
<tr><td>grep-type</td>
    <td>URI</td>
    <td>Angir typen til "eksamensordning"</td>
    <td>1</td>
</tr>
</tr>
<tr><td>status</td>
    <td>URI</td>
    <td>Angir om eksamensordningen er "publisert" (er gjeldende/gyldig) eller "utgått"</td>
    <td>1</td>
</tr>
</tr>
<tr><td>sist-endret</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td>
    <td>Angir når det sist ble gjort endringer i datagrunnlaget til eksamensordningen</td>
    <td>1</td>
</tr>
</table>