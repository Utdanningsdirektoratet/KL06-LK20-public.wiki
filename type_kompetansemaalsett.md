> - Denne siden er en del av 
>    - [[Mer i dybden]]
>    - [[Liste over alle typene i Grep]]
> - Se også ordliste-oppslag på [[kompetansemålsett]]

<!-- <br>&#128679; &#128679; &#128679; Denne siden er ikke ferdig...  &#128679; &#128679; &#128679;
-->

<a name="xxx"></a>
# 1. kompetansemaalsett
###### Beskrivelse 
Et sett med kompetansemål, gruppert under hovedområder, som gjelder for et angitt sett med trinn eller nivå etter Kunnskapsløftet LK06.

Forekomster av denne grep-typen: Se <a href="https://data.udir.no/kl06/v201906/kompetansemaalsett">json-array</a>.

Se også [[kompetansemaalsett_lk20|type_kompetansemaalsett_lk20]]

###### Attributter, kompetansemaalsett

<table>
<tr><th>Attributt</th>
    <th>Type</th>
    <th>Beskrivelse</th>
    <th>Multiplisistet</th>
</tr>
<tr>
    <td>id</td>
    <td>UUID</td>
    <td>Globalt unik identifikator for kompetansemålsettet</td>
    <td>1</td>
</tr>
<tr>
    <td>kode</td>
    <td>String</td>
    <td>Lokalt unik identifikator for kompetansemålsettet</td>
    <td>1</td>
</tr>
<tr>
    <td>uri</td>
    <td>URI</td>
    <td>Globalt unik URL-basert identifikator for kompetansemålsettet</td>
    <td>1</td>
</tr>
<tr>
    <td>url-data</td>
    <td>URI</td>
    <td>Unik URL-basert lenke til detaljert informasjon om kompetansemålsettet</td>
    <td>1</td>
</tr>
<tr>
    <td>tittel</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>kompetansemålsettets tittel</td>
    <td>1..*</td>
</tr>
<tr>
    <td>grep-type</td>
    <td>URI</td>
    <td>Angir typen til "kompetansemaalsett"</td>
    <td>1</td>
</tr>
<tr>
    <td>etter-fag</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td>
    <td>Referanse(r) til objekter (av typen [[opplaeringsfag|type_opplaeringsfag]]) som angir hva en gruppe elever/lærlinger/privatister som er knyttet til dette kompetansemålsettet skal undervises i (fungerer som bro mellom fagkode og læreplan-sfæren)</td>
    <td>0..*</td>
</tr>
<tr>
    <td>programfag</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td>
    <td>Referanse(r) til objekt(er) (av typen [[programfag|type_programfag]]) som angir hvilke(t) programfag det tilhører</td>
    <td>0..*</td>
</tr>
<tr>
    <td>hovedomraader-i-kontekst-av-kompetansemaalsett</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td>
    <td>Referanse(r) til objekt(er) (av typen [[hovedomraade|type_hovedomraade]]) som angir hvilke(t) hovedområde(r) det inneholder</td>
    <td>0..*</td>
</tr>
<tr>
    <td>tilhoerer-laereplan</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Referanseobjekt</a></td>
    <td>Referanse til objekt (av typen [[laereplan|type_laereplan]]) som angir hvilken læreplan det tilhører</td>
    <td>1</td>
</tr>
<tr><td>maal-for-kompetansemaalene-overskrift</td><td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-23-språkversjonert-tekst">språkversjonert tekst</a></td><td>Teksten (språkversjonert) som kommer som ingess under kompetansemål-overskriften i læreplanen, og som innleder listen av kompetansemålene som hører til kompetansemålsettet.<br>
Eksempel: "Mål for opplæringen er at eleven skal kunne"</td><td>1</td></tr>
<tr>
    <td>benyttes-paa-aarstrinn</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td>
    <td>Liste over årstrinn som dette kompetansemålsettet gjelder for</td>
    <td>1</td>
</tr>
<tr>
    <td>etter-aarstrinn</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td>
    <td>Egenskap for kompetansemålsett for å angi etter hvilket årstrinn kompetansen som er beskrevet i kompetansemålsettet skal være oppnådd</td>
    <td>1</td>
</tr>