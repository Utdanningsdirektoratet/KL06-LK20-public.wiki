> - Denne siden er en del av 
>    - [[Mer i dybden]]
>    - [[Liste over alle typene i Grep]]
<!--
> - Se også ordliste-oppslag på [[XXX]]
-->

<!-- <br>&#128679; &#128679; &#128679; Denne siden er ikke ferdig...  &#128679; &#128679; &#128679;
-->

<a name="fagtype"></a>
# 1. Fagtype
###### Beskrivelse 
Grep-type som brukes til gruppering av fag etter <a href="https://sokeresultat.udir.no/?query=udir-1"><i>Rundskriv Udir-1-[et gitt årstall]</a></i>.<br>
<a href="https://data.udir.no/kl06/v201906/fagtyper">Liste over fagtyper</a>:
- Felles programfag
- Fellesfag
- Grunnskolefag
- Individuell opplæringsplan
- Prosjekt til fordypning
- Uspesifisert programfag
- Valgfag
- Valgfritt programfag
- Yrkesfaglig fordypning


###### Attributter, fagtype

<table>
<tr><th>Attributt</th>
    <th>Type</th>
    <th>Beskrivelse</th>
    <th>Multiplisistet</th>
</tr>

<tr><td>id</td>
    <td>URI</td>
    <td>Globalt unik identifikator for fagtypen</td>
    <td>1</td>
</tr>
</tr>
<tr><td>kode</td>
    <td>String</td>
    <td>Lokalt unik identifikator for fagtypen</td>
    <td>1</td>
</tr>
</tr>
<tr><td>url-data</td>
    <td>URI</td>
    <td>Unik URL-basert lenke til detaljert informasjon om fagtypen</td>
    <td>1</td>
</tr>
</tr>
<tr><td>tittel</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>Fagtypens tittel</td>
    <td>1..*</td>
</tr>
</tr>
<tr><td>grep-type</td>
    <td>URI</td>
    <td>Angir typen til "fagtype"</td>
    <td>1</td>
</tr>
</tr>
<tr><td>status</td>
    <td>URI</td>
    <td>Angir om fagtypen er "publisert" (er gjeldende/gyldig) eller "utgått"</td>
    <td>1</td>
</tr>
</tr>
<tr><td>opplaeringsnivaa</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Referanseobjekt</a></td>
    <td>Referanse til objekt (av typen [[opplaeringsnivaa|type_opplaeringsnivaa]]) som angir i hviket opplæringsnivå fagtypen gjelder</td>
    <td>0..*</td>
</tr>
</tr>
<tr><td>rekkefoelge</td>
    <td>Int</td>
    <td>Angir hvor i rekken elementet skal listes sammen med de andre fagtypene</td>
    <td>1</td>
</tr>
<tr>
    <td>kortform</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>Kortform av tittel</td>
    <td>0..1</td>
</tr>
</table>