> - Denne siden er en del av 
>    - [[Mer i dybden]]
>    - [[Liste over alle typene i Grep]]
> - Se også ordliste-oppslag på [[merkelapp]]
> - English version: [[merkelapp|eng_type_merkelapp]]


<!-- <br>&#128679; &#128679; &#128679; Denne siden er ikke ferdig...  &#128679; &#128679; &#128679;
-->

Forekomster av denne grep-typen: Se <a href="https://data.udir.no/kl06/v201906/merkelapper">json-array</a>.

<a name="merkelapp"></a>
# 1. Merkelapp
###### Beskrivelse 
semantisk knagg som kan festes til fagkoder, læreplaner, opplæringsfag og programområder for markering og filtreringSe liste over mulige <a href="https://data.udir.no/kl06/v201906/merkelapper">merkelapper</a>.

**Merknad:** Eksempler på instanser: «Valgfag», «For voksenopplæring», «Særløp», «Forsøk», «Lærlingplan».

###### Attributter, merkelapp

<table>
<tr><th>Attributt</th>
    <th>Type</th>
    <th>Beskrivelse</th>
    <th>Multiplisitet</th>
</tr>

<tr><td>id</td>
    <td>UUID</td>
    <td>Globalt unik identifikator for merkelappen</td>
    <td>1</td>
</tr>
<tr><td>kode</td>
    <td>String</td>
    <td>Lokalt unik identifikator for merkelappen</td>
    <td>1</td>
</tr>
<tr><td>url-data</td>
    <td>URI</td>
    <td>Unik URL-basert lenke til detaljert informasjon om merkelappen</td>
    <td>1</td>
</tr>
<tr><td>tittel</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>Merkelappens tittel</td>
    <td>1..*</td>
</tr>
<tr><td>grep-type</td>
    <td>URI</td>
    <td>Angir typen til "merkelapp"</td>
    <td>1</td>
</tr>
<tr>
<td>tilknyttede-fag</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td>
    <td>Referanse(r) til objekter (av typen [[fagkode|type_fagkode]]) som angir hvilke fagkoder som er markert med denne merkelappen</td>
    <td>0..*</td>
</tr>
<tr>
<td>tilknyttede-laereplaner</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td>
    <td>Referanse(r) til objekter (av typen [[laereplan (LK06)|type_laereplan]] eller [[laereplan_lk20|type_laereplan_lk20]]) som angir hvilke læreplaner som er markert med denne merkelappen</td>
    <td>0..*</td>
</tr>
<tr>
<td>tilknyttede-programomraader</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td>
    <td>Referanse(r) til objekter (av typen [[programomraade|type_programomraade]]) som angir hvilke programomraader som er markert med denne merkelappen</td>
    <td>0..*</td>
</tr>
<tr><td>kan-knyttes-til-fag</td>
    <td>Boolean</td>
    <td>Om merkelappen kan brukes til å merke fagkoder eller ikke</td>
    <td>1</td>
</tr>
<tr><td>kan-knyttes-til-laereplan</td>
    <td>Boolean</td>
    <td>Om merkelappen kan brukes til å merke læreplaner eller ikke</td>
    <td>1</td>
</tr>
<tr><td>kan-knyttes-til-programomraade</td>
    <td>Boolean</td>
    <td>Om merkelappen kan brukes til å merke programområder eller ikke</td>
    <td>1</td>
</tr>
<tr>
    <td>gyldig-fra</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td>
    <td>Egenskap for merkelapp for å angi fra hvilken dato den er gyldig</td>
    <td>0..1</td>
</tr>
<tr>
    <td>gyldig-til</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td>
    <td>Egenskap for merkelapp for å angi siste dato den er gyldig</td>
    <td>0..1</td>
</tr>
<tr>
    <td>sist-endret</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td>
    <td>Angir når det sist ble gjort endringer i datagrunnlaget til merkelapp</td>
    <td>1</td>
</tr>
<tr>
    <td>status</td>
    <td>URI</td>
    <td>Angir om merkelapp er "publisert" (er gjeldende/gyldig) eller "utgått"</td>
    <td>1</td>
</tr>
<tr>
    <td>kortform</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>Kortform av tittel</td>
    <td>0..*</td>
</tr>
<tr>
    <td>rekkefoelge</td>
    <td>Int</td>
    <td>Angir plass i rekkefølgen når elementet listes sammen med andre av samme type</td>
    <td>1</td>
</tr>
</table>
