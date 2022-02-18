Denne siden er en del av [[Mer i dybden]]

<a name="fagkode"></a>
##### 1. Type
###### Beskrivelse 
.

###### Attributter, [type]

<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>

<tr><td>id</td><td>UUID</td><td>Globalt unik identifikator for [type]</td><td>1</td></tr>


<tr><td>id</td><td>UUID</td><td>Globalt unik identifikator for [type]</td><td>1</td></tr>

<tr><td>kode</td><td>String</td><td>Lokalt unik identifikator for [type]</td><td>1</td></tr>

<tr><td>uri</td><td>URI</td><td>Unik URL-basert identifikator for [type]</td><td>1</td></tr>

<tr><td>url-data</td><td>URI</td><td>Unik URL-basert lenke til detaljert informasjon om [type]</td><td>1</td></tr>

<tr><td>tittel</td><td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td><td>Fagkodens tittel</td><td>1..*</td></tr>

<tr><td>grep-type</td><td>URI</td><td>Angir typen til "[type]"</td><td>1</td></tr>

<tr><td>status</td><td>URI</td><td>Angir om fagkoden er "publisert" (er gjeldende/gyldig) eller "utgått"</td><td>1</td></tr>

<tr><td>sist-endret</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td><td>Angir når det sist ble gjort endringer i datagrunnlaget til [type]</td><td>1</td></tr>

<tr><td>refType</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td><td>
Referanse(r) til objekter (av typen [[refType|type_refType]]). Se liste over alle <a href="https://data.udir.no/kl06/v201906/TYPER">refTyper</a>.</td><td>0..*</td></tr>

<tr><td>refType</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Referanseobjekt</a></td>
<td>Referanse til objekt (av grep-typen [refType] (se <a href="https://data.udir.no/kl06/v201906/refType">liste</a>)) som angir hvilken [refType] ....</td><td>0..1</td></tr>
</table>