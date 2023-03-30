> - Denne siden er en del av 
>    - [[Mer i dybden]]
>    - [[Liste over alle typene i Grep]]
> - Se også ordliste-oppslag på [[vurderingsuttrykk]]

<a name="vurderingsuttrykk"></a>
# 1. vurderingsuttrykk
###### Beskrivelse 
Element for vurderingsordning (element i fagkode) for å angi om det skal gis tallkarakterer eller om det skal benyttes andre uttrykk for vurderingen.

Forekomster av denne grep-typen: Se <a href="https://data.udir.no/kl06/v201906/vurderingsuttrykk">json-array</a>.

###### Attributter, vurderingsuttrykk

<table>
<tr><th>Attributt</th>
    <th>Type</th>
    <th>Beskrivelse</th>
    <th>Multiplisistet</th>
</tr>

<tr><td>id</td>
    <td>UUID</td>
    <td>Globalt unik identifikator for vurderingsuttrykket</td>
    <td>1</td>
</tr>
</tr>
<tr><td>kode</td>
    <td>String</td>
    <td>Lokalt unik identifikator for vurderingsuttrykket</td>
    <td>1</td>
</tr>
</tr>
<tr><td>uri</td>
    <td>URI</td>
    <td>Unik URL-basert identifikator for vurderingsuttrykket</td>
    <td>1</td>
</tr>
<tr><td>url-data</td>
    <td>URI</td>
    <td>Unik URL-basert lenke til detaljert informasjon om vurderingsuttrykket</td>
    <td>1</td>
</tr>
</tr>
<tr><td>tittel</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>vurderingsuttrykkets tittel</td>
    <td>1..*</td>
</tr>
</tr>
<tr><td>grep-type</td>
    <td>URI</td>
    <td>Angir typen til "vurderingsuttrykk"</td>
    <td>1</td>
</tr>
</tr>
<!--
<tr><td>status</td>
    <td>URI</td>
    <td>Angir om vurderingsuttrykket er "publisert" (er gjeldende/gyldig) eller "utgått"</td>
    <td>1</td>
</tr>
</tr>
-->
<tr><td>sist-endret</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td>
    <td>Angir når det sist ble gjort endringer i datagrunnlaget til vurderingsuttrykket</td>
    <td>1</td>
</tr>
</table>