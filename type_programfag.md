> - Denne siden er en del av 
>    - [[Mer i dybden]]
>    - [[Liste over alle typene i Grep]]
> - Se også ordliste-oppslag på [[programfag]]

<!-- <br>&#128679; &#128679; &#128679; Denne siden er ikke ferdig...  &#128679; &#128679; &#128679;
-->

<a name="programfag"></a>
# 1. programfag
###### Beskrivelse 
Delmengde av læreplan (LK06) for inndeling av det faglige innholdet i logiske blokker (gjelder læreplaner som har programfag i stedet for hovedområder).

Merk at programfag kan ha underliggende hovedområder.

Forekomster av denne grep-typen: Se <a href="https://data.udir.no/kl06/v201906/programfag">json-array</a>.

###### Attributter, programfag

<table>
<tr><th>Attributt</th>
    <th>Type</th>
    <th>Beskrivelse</th>
    <th>Multiplisistet</th>
</tr>
<tr>
    <td>id</td>
    <td>UUID</td>
    <td>Globalt unik identifikator for programfaget</td>
    <td>1</td>
</tr>
<tr>
    <td>kode</td>
    <td>String</td>
    <td>Lokalt unik identifikator for programfaget</td>
    <td>1</td>
</tr>
<tr>
    <td>uri</td>
    <td>URI</td>
    <td>Globalt unik URL-basert identifikator for programfaget</td>
    <td>1</td>
</tr>
<tr>
    <td>url-data</td>
    <td>URI</td>
    <td>Unik URL-basert lenke til detaljert informasjon om programfaget</td>
    <td>1</td>
</tr>
<tr>
    <td>tittel</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>Programfagets tittel</td>
    <td>1..*</td>
</tr>
<tr>
    <td>grep-type</td>
    <td>URI</td>
    <td>Angir typen til "programfag"</td>
    <td>1</td>
</tr>
<tr>
    <td>beskrivelse</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>Beskrivelse av programfaget hvis programfaget ikke har underliggende hovedområder</td>
    <td>0..*</td>
</tr>
<tr>
    <td><a href="underliggende-hovedomraader">underliggende-hovedomraader</a></td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td>
    <td>Referanse(r) til objekter (av typen [[hovedomraade|type_hovedomraade]]) for å angi underliggende hovedområder</td>
    <td>0..*</td>
</tr>
</table>

<a name="underliggende-hovedomraader"></a>
## 1.1 underliggende-hovedomraader
###### Beskrivelse 
xxx.

###### Attributter, underliggende-hovedomraader
<table>
<tr><th>Attributt</th>
    <th>Type</th>
    <th>Beskrivelse</th>
    <th>Multiplisistet</th>
</tr>
<tr>
    <td>rekkefoelge</td>
    <td>Int</td>
    <td>Egenskap som angir rekkefølgen når hovedområdet listes sammen med andre</td>
    <td>1</td>
</tr>
<tr>
    <td>kode</td>
    <td>String</td>
    <td>Lokalt unik identifikator for hovedområdet</td>
    <td>1</td>
</tr>
<tr>
    <td>uri</td>
    <td>URI</td>
    <td>Globalt unik URL-basert identifikator for hovedområdet</td>
    <td>1</td>
</tr>
<tr>
    <td>url-data</td>
    <td>URI</td>
    <td>Unik URL-basert lenke til detaljert informasjon om hovedområdet</td>
    <td>1</td>
</tr>
<tr>
    <td>tittel</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>Hovedområdets tittel</td>
    <td>1..*</td>
<tr>
    <td><a href="gyldighet">gyldighet</a></td>
    <td>Objekt</td>
    <td>Angir gyldighetsinformasjon for referansen til hovedområdet</td>
    <td>1</td>
</tr>
<tr>
    <td>id</td>
    <td>UUID</td>
    <td>Globalt unik identifikator for hovedområdet</td>
    <td>1</td>
</tr>
<tr>
    <td>grep-type</td>
    <td>URI</td>
    <td>Angir typen til "hovedomraaade"</td>
    <td>1</td>
</tr>
<tr>
    <td>status</td>
    <td>URI</td>
    <td>Angir om hovedområdet er "publisert" (er gjeldende/gyldig) eller "utgått"</td>
    <td>1</td>
</tr>
</table>

<a name="gyldighet"></a>
### 1.1.1. gyldighet
###### Beskrivelse 
Egenskap for merknad for å angi når den er gyldig.

###### Attributter, gyldighet
<table>
<tr>
    <th>Attributt</th>
    <th>Type</th>
    <th>Beskrivelse</th>
    <th>Multiplisistet</th>
</tr>
<tr>
    <td><a href="gyldig-fra">gyldig-fra</a></td>
    <td>Objekt</td>
    <td><a href="wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">datostempel</a></td>
    <td>1</td>
</tr>
<tr>
    <td><a href="gyldig-til">gyldig-til</a></td>
    <td>Objekt</td>
    <td><a href="wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">datostempel</a></td>
    <td>1</td>
</tr>
</table>