> - Denne siden er en del av 
>    - [[Mer i dybden]]
>    - [[Liste over alle typene i Grep]]
> - Se også ordliste-oppslag på [[grunnleggende ferdighet]]
> - English version: [[grunnleggende_ferdighet_lk20|eng_type_grunnleggende_ferdighet_lk20]]

<a name="grunnleggende_ferdighet_lk20"></a>
# 1. grunnleggende_ferdighet_lk20
###### Beskrivelse 
del av den samlede kompetansen i et fag som består i én av de fem ferdighetene lesing, skriving, regning, muntlige ferdigheter og digitale ferdigheter

**Merknad:** Kilde: Udirs rammeverk for grunnleggende ferdigheter. De grunnleggende ferdighetene forekommer i de læreplanene der de er aktuelle for faget, og har da en egen fagspesifikk beskrivelse. Begrepet finnes bare i LK20, og har derfor ikke noe felles overbegrep.

Forekomster av denne grep-typen: Se <a href="https://data.udir.no/kl06/v201906/grunnleggende-ferdigheter-lk20">json-array</a>.

###### Attributter, grunnleggende_ferdighet_lk20

<table>
<tr><th>Attributt</th>
    <th>Type</th>
    <th>Beskrivelse</th>
    <th>Multiplisitet</th>
</tr>
<tr>
    <td>lenke-til-beskrivelse</td>
    <td>URI</td>
    <td>URL til offisiell beskrivelse av den grunnleggende ferdigheten (ikke i bruk foreløpig)</td>
    <td>1</td>
</tr>
<tr>
    <td>rekkefoelge</td>
    <td>Int</td>
    <td>Rekkefølge den er i når den listes sammen med flere grunnleggende ferdigheter</td>
    <td>1</td>
</tr>
<tr>
    <td>id</td>
    <td>UUID</td>
    <td>Globalt unik identifikator for den grunnleggende ferdigheten</td>
    <td>1</td>
</tr>
<tr><td>kode</td>
    <td>String</td>
    <td>Lokalt unik identifikator for den grunnleggende ferdigheten</td>
    <td>1</td>
</tr>
<tr><td>uri</td>
    <td>URI</td>
    <td>Unik URL-basert identifikator for den grunnleggende ferdigheten</td>
    <td>1</td>
</tr>
<tr><td>url-data</td>
    <td>URI</td>
    <td>Unik URL-basert lenke til detaljert informasjon om den grunnleggende ferdigheten</td>
    <td>1</td>
</tr>
<tr><td>tittel</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>Tittelen til den grunnleggende ferdigheten</td>
    <td>1..*</td>
</tr>
<tr><td>grep-type</td>
    <td>URI</td>
    <td>Angir typen til "grunnleggende_ferdighet_lk20"</td>
    <td>1</td>
</tr>
<tr>
    <td>status</td>
    <td>URI</td>
    <td>Angir om den grunnleggende ferdigheten er "publisert" (er gjeldende/gyldig) eller "utgått"</td>
    <td>1</td>
</tr>
<tr><td>sist-endret</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td>
    <td>Angir når det sist ble gjort endringer i datagrunnlaget til den grunnleggende ferdigheten</td>
    <td>1</td>
</tr>
</table>