> - Denne siden er en del av 
>    - [[Mer i dybden]]
>    - [[Liste over alle typene i Grep]]
> - Se også ordliste-oppslag på [[tverrfaglig tema]]
> - English version: [[tverrfaglig_tema_lk20|eng_type_tverrfaglig_tema_lk20]]

<!-- <br>&#128679; &#128679; &#128679; Denne siden er ikke ferdig...  &#128679; &#128679; &#128679;
-->

<a name="tverrfaglig_tema_lk20"></a>
# 1. tverrfaglig_tema_lk20
###### Beskrivelse 
tema som er prioritert på tvers av fag: folkehelse og livsmestring, demokrati og medborgerskap eller bærekraftig utvikling <a href="https://data.udir.no/kl06/v201906/tverrfaglige-temaer-lk20">Se liste over forekomster av tverrfaglig_tema_lk20</a>.

**Merknad:** Temaene forekommer i de læreplanene der de er aktuelle for faget, og har da en egen fagspesifikk beskrivelse. Begrepet finnes bare i LK20, og har derfor ikke noe felles overbegrep.

###### Attributter, tverrfaglig_tema_lk20

<table>
<tr>
<th>Attributt</th>
    <th>Type</th>
    <th>Beskrivelse</th>
    <th>Multiplisitet</th>
</tr>
<tr>
    <td>lenke-til-beskrivelse</td>
    <td>URL</td>
    <td>URL til nettside på udir.no om det tverrfaglige temaet (for tiden ikke i bruk, verdien er <code>null</code>)</td>
    <td>0..1</td>
</tr>
<tr>
    <td>rekkefoelge</td>
    <td>Int</td>
    <td>Angir plass i rekken når dette listes sammen med andre tverrfaglige temaer</td>
    <td>1</td>
</tr>
<tr>
    <td>id</td>
    <td>UUID</td>
    <td>Globalt unik identifikator for det tverrfaglige temaet</td>
    <td>1</td>
</tr>
<tr>
    <td>kode</td>
    <td>String</td>
    <td>Lokalt unik identifikator for det tverrfaglige temaet</td>
    <td>1</td>
</tr>
<tr>
    <td>uri</td>
    <td>URI</td>
    <td>Globalt unik URL-basert identifikator for det tverrfaglige temaet</td>
    <td>1</td>
</tr>
<tr>
    <td>url-data</td>
    <td>URI</td>
    <td>Unik URL-basert lenke til detaljert informasjon om det tverrfaglige temaet</td>
    <td>1</td>
</tr>
<tr>
    <td>tittel</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>Det tverrfaglige temaets tittel</td>
    <td>1..*</td>
</tr>
<tr>
    <td>grep-type</td>
    <td>URI</td>
    <td>Angir typen til "tverrfaglig_tema_lk20"</td>
    <td>1</td>
</tr>
<tr>
    <td>status</td>
    <td>URI</td>
    <td>Angir om det tverrfaglige temaet er "publisert" (er gjeldende/gyldig) eller "utgått"</td>
    <td>1</td>
</tr>
<tr>
    <td>sist-endret</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td><td>Angir når det sist ble gjort endringer i datagrunnlaget til det tverrfaglige temaet</td>
    <td>1</td>
</tr>
</table>