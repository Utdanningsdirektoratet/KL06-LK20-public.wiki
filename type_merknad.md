> - Denne siden er en del av 
>    - [[Mer i dybden]]
>    - [[Liste over alle typene i Grep]]
> - Se også ordliste-oppslag på [[merknad]]
<!-- 
> - Se også ordliste-oppslag på [[merknad]]
-->
<!-- <br>&#128679; &#128679; &#128679; Denne siden er ikke ferdig...  &#128679; &#128679; &#128679;
-->

<a name="merknad"></a>
# 1. merknad
###### Beskrivelse 
Fag- og vitnemålsmerknader som kan benyttes ved dokumentasjon av opplæringen, angitt i retningslinjer for føring av vitnemål og kompetansebevis fra Utdanningsdirektoratet.
Se liste over mulige <a href="https://data.udir.no/kl06/v201906/merknader">merknader</a>.

Forekomster av denne grep-typen: Se <a href="https://data.udir.no/kl06/v201906/merknader">json-array</a>.

###### Attributter, merkelapp

<table>
<tr>
    <th>Attributt</th>
    <th>Type</th>
    <th>Beskrivelse</th>
    <th>Multiplisistet</th>
</tr>
<tr><td>id</td>
    <td>UUID</td>
    <td>Globalt unik identifikator for merknaden</td>
    <td>1</td>
</tr>
<tr><td>kode</td>
    <td>String</td>
    <td>Lokalt unik identifikator for merknaden</td>
    <td>1</td>
</tr>
<tr>
    <td>url-data</td>
    <td>URI</td>
    <td>Unik URL-basert lenke til detaljert informasjon om merknaden</td>
    <td>1</td>
</tr>
<tr>
    <td>tittel</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>Merknadens tittel</td>
    <td>1..*</td>
</tr>
    <td>uri</td>
    <td>URI</td>
    <td>Globalt unik URL-basert identifikator for merknaden</td>
    <td>1</td>
</tr>
<tr>
    <td>grep-type</td>
    <td>URI</td>
    <td>Angir typen til "merknad"</td>
    <td>1</td>
</tr>
<tr>
    <td>status</td>
    <td>URI</td>
    <td>Angir om merknaden er "publisert" (er gjeldende/gyldig) eller "utgått"</td>
    <td>1</td>
</tr>
<tr>
    <td>tidligere-navn</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td>
    <td>Referanse(r) til objekt(er) (av typen [[tidligere-navn|type_tidligere-navn]]) for å angi tidligere versjon av "tittel"</td>
    <td>0..*</td>
</tr>
<tr>
    <td>sist-endret</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td>
    <td>Angir når det sist ble gjort endringer i datagrunnlaget til merknaden</td>
    <td>1</td>
</tr>
<tr>
<td>relaterte-aarstrinn</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td>
    <td>Referanse(r) til objekter (av typen [[aarstrinn|type_aarstrinn]]) som angir hvilke årstrrinn den er aktuell for</td>
    <td>0..*</td>
</tr>
<td>opplaeringsnivaa</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td>
    <td>Referanse(r) til objekter (av typen [[opplaeringsnivaa|type_opplaeiringsnivaa]]) som angir hvilke opplæringsnivå den er aktuell for</td>
    <td>0..*</td>
</tr>
<tr>
    <td>kortform</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>Kortform av tittel</td>
    <td>1..*</td>
</tr>
<tr>
    <td>merknads-type</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Referanseobjekt</a></td>
    <td>Referanse til objekt (av typen [[merknadstype|type_merknadstype]]) for å angi om den enten er en "Fagmerknad" eller "Vitnemålsmerknad"<br>
    Note to self: her burde det jo ikke vært bindestrek! (glipp, men vi gjør ikke noe med det nå...)</td>
    <td>1</td>
</tr>
<tr>
    <td><a href="dokumenttype">dokumenttype</a></td>
    <td>Objekt</td>
    <td>Referanse til objekt (av typen [[dokumenttype|type_dokumenttype]]) for å angi om merknaden enten gjelder dokumenttypen "kompetansebevis" eller "Vitnemål"</td>
    <td>1</td>
</tr>
<tr>
<td>relaterte-fag</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td>
    <td>Referanse(r) til objekter (av typen [[fagkode|type_fagkode]]) som angir hvilke fagkoder denne merknaden gjelder for</td>
    <td>0..*</td>
</tr>
<tr><td><a href="gyldighetsperiode">gyldighetsperiode</a></td>
    <td>Objekt</td>
    <td>Egenskap for merknad for å angi når den er gyldig</td>
    <td>0..1</td>
</tr>
<tr><td>kan-knyttes-til-fag</td>
    <td>Boolean</td>
    <td>Om merkelappen kan brukes til å merke fakgoder eller ikke</td>
    <td>0..1</td>
</tr>
<tr><td>kan-knyttes-til-laereplan</td>
    <td>Boolean</td>
    <td>Om merkelappen kan brukes til å merke læreplaner eller ikke</td>
    <td>0..1</td>
</tr>
<tr><td>kan-knyttes-til-programomraade</td>
    <td>Boolean</td>
    <td>Om merkelappen kan brukes til å merke programområder eller ikke</td>
    <td>0..1</td>
</tr>
</table>

<a name="dokumenttype"></a>
## 1.1 dokumenttype
###### Beskrivelse 
Egenskap for merknad for å angi om merknaden enten gjelder "Kompetansebevis" eller "Vitnemål".

###### Attributter, dokumenttype

<table>
<tr>
    <th>Attributt</th>
    <th>Type</th>
    <th>Beskrivelse</th>
    <th>Multiplisistet</th>
</tr>
<tr>
    <td>beskrivelse</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>Merknadens tittel</td>
    <td>1..*</td>
</tr>
<tr>
    <td>uri</td>
    <td>URI</td>
    <td>Globalt unik URL-basert identifikator for merknaden</td>
    <td>1</td>
</tr>
<tr>
    <td>grep-type</td>
    <td>URI</td>
    <td>Angir typen til "merknad"</td>
    <td>1</td>
</tr>
</table>

<a name="gyldighetsperiode"></a>
## 1.2. gyldighetsperiode
###### Beskrivelse 
Egenskap for merknad for å angi når den er gyldig.

###### Attributter, gyldighetsperiode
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
    <td>Fra når merknaden er gyldig</td>
    <td>1</td>
</tr>
<tr>
    <td><a href="gyldig-til">gyldig-til</a></td>
    <td>Objekt</td>
    <td>Til når merknaden er gyldig</td>
    <td>1</td>
</tr>
</table>

<a name="gyldig-fra"></a>
### 1.2.1. gyldig-fra
###### Beskrivelse 
Fra når merknaden er gyldig.

###### Attributter, gyldig-fra
<table>
<tr>
    <th>Attributt</th>
    <th>Type</th>
    <th>Beskrivelse</th>
    <th>Multiplisistet</th>
</tr>
<tr>
    <td>overskrift</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>Overskriften "Gjelder fra <>" på flere språk</td>
    <td>1..*</td>
</tr>
<tr>
    <td>dato</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#tidsstempel">tidsstempel</a></td>
    <td>Datoen merknaden gjelder fra</td>
    <td>1</td>
</tr>
</table>


<a name="gyldig-fra"></a>
### 1.2.2. gyldig-til
###### Beskrivelse 
Til når merknaden er gyldig.

###### Attributter, gyldig-fra
<table>
<tr>
    <th>Attributt</th>
    <th>Type</th>
    <th>Beskrivelse</th>
    <th>Multiplisistet</th>
</tr>
<tr>
    <td>overskrift</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>Overskriften "Gjelder til <>" på flere språk</td>
    <td>1..*</td>
</tr>
<tr>
    <td>dato</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#tidsstempel">tidsstempel</a></td>
    <td>Datoen merknaden gjelder til</td>
    <td>1</td>
</tr>
</table>