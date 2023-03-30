> - Denne siden er en del av 
>    - [[Mer i dybden]]
>    - [[Liste over alle typene i Grep]]
> - Se også ordliste-oppslag på [[merkelapp]]


<!-- <br>&#128679; &#128679; &#128679; Denne siden er ikke ferdig...  &#128679; &#128679; &#128679;
-->

Forekomster av denne grep-typen: Se <a href="https://data.udir.no/kl06/v201906/merkelapper">json-array</a>.

<a name="merkelapp"></a>
# 1. Merkelapp
###### Beskrivelse 
Grep-type som brukes som egenskaper for objekter av grep-typene læreplan (både LK06 og LK20), fagkode og opplæringsfag som tilknytter objektene en semantisk knagg/tag til markerings- og filtreringsformål. Se liste over mulige <a href="https://data.udir.no/kl06/v201906/merkelapper">merkelapper</a>.

###### Attributter, merkelapp

<table>
<tr><th>Attributt</th>
    <th>Type</th>
    <th>Beskrivelse</th>
    <th>Multiplisistet</th>
</tr>

<tr><td>id</td>
    <td>UUID</td>
    <td>Globalt unik identifikator for merkelappen</td>
    <td>1</td>
</tr>
</tr>
<tr><td>kode</td>
    <td>String</td>
    <td>Lokalt unik identifikator for merkelappen</td>
    <td>1</td>
</tr>
</tr>
<tr><td>url-data</td>
    <td>URI</td>
    <td>Unik URL-basert lenke til detaljert informasjon om merkelappen</td>
    <td>1</td>
</tr>
</tr>
<tr><td>tittel</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>Merkelappens tittel</td>
    <td>1..*</td>
</tr>
</tr>
<tr><td>grep-type</td>
    <td>URI</td>
    <td>Angir typen til "merkelapp"</td>
    <td>1</td>
</tr>
<tr>
<td>tilknyttede-fag</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td>
    <td>Referanse(r) til objekter (av typen [[fagkdoe|type_fagkode]]) som angir hvilke fagkoder som er markert med denne merkelappen</td>
    <td>0..*</td>
</tr>
<tr>
<td>tilknyttede-laereplaner</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td>
    <td>Referanse(r) til objekter (av typen [[laereplan (LK06)|type_laereplan]] eller [[laereplan_lk20_|type_laereplan_lk20]] ) som angir hvilke læreplaner som er markert med denne merkelappen</td>
    <td>0..*</td>
</tr>
<tr>
<td>tilknyttede-programomraader</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td>
    <td>Referanse(r) til objekter (av typen [[programomraade)|type_programomraade]]) som angir hvilke programomraader som er markert med denne merkelappen</td>
    <td>0..*</td>
</tr>
</tr>
<tr><td>kan-knyttes-til-fag</td>
    <td>Boolean</td>
    <td>Om merkelappen kan brukes til å merke fakgoder eller ikke</td>
    <td>0..1</td>
</tr>
</tr>
<tr><td>kan-knyttes-til-laereplan</td>
    <td>Boolean</td>
    <td>Om merkelappen kan brukes til å merke læreplaner eller ikke</td>
    <td>0..1</td>
</tr>
</tr>
<tr><td>kan-knyttes-til-programomraade</td>
    <td>Boolean</td>
    <td>Om merkelappen kan brukes til å merke programområder eller ikke</td>
    <td>0..1</td>
</tr>