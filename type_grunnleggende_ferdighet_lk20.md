> - Denne siden er en del av 
>    - [[Mer i dybden]]
>    - [[Liste over alle typene i Grep]]
> - Se også ordliste-oppslag på [[grunnleggende ferdigheter]]

<a name="grunnleggende_ferdighet_lk20"></a>
# 1. grunnleggende_ferdighet_lk20
###### Beskrivelse 
Type element som beskriver hver av de fem ferdighetene lesing, skriving, regning, muntlige ferdigheter og digitale ferdigheter (forekommer i de enkelte læreplanene der de er ansett som mest aktuelle for faget, og har der sin egen fagspesifikke beskrivelse).

Forekomster av denne grep-typen: Se <a href="https://data.udir.no/kl06/v201906/grunnleggende-ferdigheter-lk20">json-array</a>.

###### Attributter, grunnleggende_ferdighet_lk20

<table>
<tr><th>Attributt</th>
    <th>Type</th>
    <th>Beskrivelse</th>
    <th>Multiplisistet</th>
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
</tr>
<tr><td>tittel</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>Tittelen til den grunnleggende ferdigheten</td>
    <td>1..*</td>
</tr>
</tr>
<tr><td>grep-type</td>
    <td>URI</td>
    <td>Angir typen til "grunnleggende_ferdighet_lk20"</td>
    <td>1</td>
</tr>
</tr>
<tr>
    <td>status</td>
    <td>URI</td>
    <td>Angir om den grunnleggende ferdigheten er "publisert" (er gjeldende/gyldig) eller "utgått"</td>
    <td>1</td>
</tr>
</tr>
<tr><td>sist-endret</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td>
    <td>Angir når det sist ble gjort endringer i datagrunnlaget til den grunnleggende ferdigheten</td>
    <td>1</td>
</tr>
</table>