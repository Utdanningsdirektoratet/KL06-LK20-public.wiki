> - Denne siden er en del av 
>    - [[Mer i dybden]]
>    - [[Liste over alle typene i Grep]]
> - Se også ordliste-oppslag på [[tidligere navn]]
> - Omtalt i en av sakene under <a href="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/wiki/Tidligere-navn-på-utdanningsprogram%2C-programområder-og-merknader-%28og-evt.-senere-utvidelser-anvendelser%29">"Videreutvikling"</a>

<!-- <br>&#128679; &#128679; &#128679; Denne siden er ikke ferdig...  &#128679; &#128679; &#128679;
-->

<a name="tidligere-navn"></a>
# 1. tidligere-navn
###### Beskrivelse 
Grep-type som bærer informasjon om tidligere tittel/navn/ordlyd på [[utdanningsprogram|type_utdanningsprogram]], [[programomraade|type_programomraade]] og [[merknad|type_merknad]], perionden den disse egenskapene gjaldt, samt referanse til objektene som gjelder i dag. <a href="https://data.udir.no/kl06/v201906/tidligere-navn/">Se liste over forekomster av tidligere-navn</a><br><br>
Dette er en helt ny Grep-type, og foreløpig har vi bare <a href="https://data.udir.no/kl06/v201906/tidligere-navn/tidligere_navn_1">én forekomst</a>. Flere historiske navn er på vei fra "redaksjonelle krefter".

###### Attributter, tidligere-navn

<table>
<tr><th>Attributt</th>
    <th>Type</th>
    <th>Beskrivelse</th>
    <th>Multiplisistet</th>
</tr>
<tr>
    <td>id</td>
    <td>UUID</td>
    <td>Globalt unik identifikator for tidligere-navn-elementet</td>
    <td>1</td>
</tr>
<tr>
    <td>kode</td>
    <td>String</td>
    <td>Lokalt unik identifikator for tidligere-navn-elementet</td>
    <td>1</td>
</tr>
<tr>
    <td>uri</td>
    <td>URI</td>
    <td>Globalt unik URL-basert identifikator for tidligere-navn-elementet</td>
    <td>1</td>
</tr>
<tr>
    <td>url-data</td>
    <td>URI</td>
    <td>Unik URL-basert lenke til detaljert informasjon om tidligere-navn-elementet</td>
    <td>1</td>
</tr>
<tr>
    <td>tittel</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>Tidligere-navn-elementets tittel</td>
    <td>1..*</td>
</tr>
<tr>
    <td>grep-type</td>
    <td>URI</td>
    <td>Angir typen til "tidligere-navn"</td>
    <td>1</td>
</tr>
<tr>
    <td>status</td>
    <td>URI</td>
    <td>Angir om semesteret er "publisert" (er gjeldende/gyldig) eller "utgått"</td>
    <td>1</td>
</tr>
<tr>
    <td>sist-endret</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td><td>Angir når det sist ble gjort endringer i datagrunnlaget til tidligere-navn-elementet</td>
    <td>1</td>
</tr>
<tr>
    <td>tidligere-navn-for</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Referanseobjekt</a></td>
    <td>Referanse til objekt av typen [[utdanningsprogram|type_utdanningsprogram]], [[programomraade|type_programomraade]] eller [[merknad|type_merknad]] som dette er tidligere navn for</td>
    <td>1</td>
</tr>
</table>