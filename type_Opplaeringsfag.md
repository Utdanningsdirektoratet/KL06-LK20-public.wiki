Denne siden er en del av [[Mer i dybden]]
<br>&#128679; &#128679; &#128679; Denne siden er ikke ferdig...  &#128679; &#128679; &#128679;
<a name="opplaeringsfag"></a>
##### 1. opplaeringsfag
###### Beskrivelse 
Strukturelt element for å angi hva en gruppe elever/lærlinger/praksiskandidater/deltakere på et gitt årstrinn skal undervises i.

###### Attributter, opplaeringsfag

<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>

<tr><td>id</td><td>UUID</td><td>Globalt unik identifikator for opplaeringsfaget</td><td>1</td></tr>

<tr><td>id</td><td>UUID</td><td>Globalt unik identifikator for opplaeringsfaget</td><td>1</td></tr>

<tr><td>kode</td><td>String</td><td>Lokalt unik identifikator for opplaeringsfaget</td><td>1</td></tr>

<tr><td>uri</td><td>URI</td><td>Unik URL-basert identifikator for opplaeringsfaget</td><td>1</td></tr>

<tr><td>url-data</td><td>URI</td><td>Unik URL-basert lenke til detaljert informasjon om opplaeringsfaget</td><td>1</td></tr>

<tr><td>tittel</td><td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td><td>Opplaeringsfagets tittel</td><td>1..*</td></tr>

<tr><td>grep-type</td><td>URI</td><td>Angir typen til "opplaeringsfag"</td><td>1</td></tr>

<tr><td>status</td><td>URI</td><td>Angir om opplaeringsfaget er "publisert" (er gjeldende/gyldig) eller "utgått"</td><td>1</td></tr>

<tr><td>sist-endret</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td><td>Angir når det sist ble gjort endringer i datagrunnlaget til opplaeringsfaget</td><td>1</td></tr>

<tr><td>merkelapper</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td><td>
Referanse(r) til objekter (av typen [[merkelapp|type_merkelapp]]) som tilknytter opplæringsfaget en semantisk knagg/tag til markerings- og filtreringsformål. Se liste over mulige <a href="https://data.udir.no/kl06/v201906/merkelapper">merkelapper</a>.</td><td>0..*</td></tr>

<!--
<tr><td>refType</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td><td>
Referanse(r) til objekter (av typen [[refType|type_refType]]). Se liste over alle <a href="https://data.udir.no/kl06/v201906/TYPER">refTyper</a>.</td><td>0..*</td></tr>
-->

<tr><td>programomraader-referanse</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td>
<td>Referanse til objekt(er) (av grep-typen [[programomraade|type_programomraade]] (se <a href="https://data.udir.no/kl06/v201906/programomraader">liste</a>)) som angir hvilke(n) programområde(r) opplæringsfaget tilhører</td><td>0..1</td></tr>

<tr><td><a href="#laereplan-referanse">laereplan-referanse</a></td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td>
<td>Referanse til objekt(er) som kobler opplæringsfaget til læreplanens kompetansemålsett for å angi målgruppen for opplæringen.<br>
Det er denne egenskapen som skaper en bro mellom administrativt kodeverk (som f.eks. [[fagkoder|type_fagkode]] og [[tilbudsstruktur]]) med innholdet i opplæringen (læreplan-sfæren) for spesifikke målgrupper (som angis i kompetansemålsett) og nivå/trinn (som angis i fagkoder).</td><td>0..1</td></tr>

</table>
&#128679; &#128679; &#128679; Denne artikkelen er under arbeid, og mer kommer under her...  &#128679; &#128679; &#128679;