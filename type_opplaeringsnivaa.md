> - Denne siden er en del av 
>    - [[Mer i dybden]]
>    - [[Liste over alle typene i Grep]]
<!--
> - Se også ordliste-oppslag på [[opplærignsnivå]]
-->
<!-- <br>&#128679; &#128679; &#128679; Denne siden er ikke ferdig...  &#128679; &#128679; &#128679;
-->

<a name="opplaeringsnivaa"></a>
# 1. opplaeringsnivaa
###### Beskrivelse 
Grep-type som brukes som egenskap for læreplan, fagtype og fag- og vitnemålsmerknader for å angi hvilke(t) opplæringsfag de gjelder for.

[[Liste over opplæringsnivå]|https://data.udir.no/kl06/v201906/opplaeringsnivaa]:
- Grunnskole
- Videregående opplæring

###### Attributter, opplaeringsnivaa

<table>
<tr>
    <th>Attributt</th>
    <th>Type</th>
    <th>Beskrivelse</th>
    <th>Multiplisistet</th>
</tr>
<tr>
    <td>id</td>
    <td>UUID</td>
    <td>Globalt unik identifikator for opplaeringsnivået</td>
    <td>1</td>
</tr>
<tr>
    <td>kode</td>
    <td>String</td>
    <td>Lokalt unik identifikator for opplaeringsnivået</td>
    <td>1</td>
</tr>
<tr>
    <td>uri</td>
    <td>URI</td>
    <td>Globalt unik URL-basedrt identifikator for opplaeringsnivået</td>
    <td>1</td>
</tr>
<tr>
    <td>url-data</td>
    <td>URI</td>
    <td>Unik URL-basert lenke til detaljert informasjon om opplaeringsnivået</td>
    <td>1</td>
</tr>
<tr>
    <td>tittel</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>Opplaeringsnivået tittel</td>
    <td>1..*</td>
</tr>
<tr>
    <td>grep-type</td>
    <td>URI</td>
    <td>Angir typen til "opplaeringsnivaa"</td>
    <td>1</td>
</tr>
<tr>
    <td>sist-endret</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td>
    <td>Angir når det sist ble gjort endringer i datagrunnlaget til opplæringsnivået</td>
    <td>1</td>
</tr>
<tr>
    <td>rekkefoelge</td>
    <td>Int</td>
    <td>Angir rekkefølgen til objektet når det forekommer i liste</td>
    <td>1</td>
</tr>
</table>