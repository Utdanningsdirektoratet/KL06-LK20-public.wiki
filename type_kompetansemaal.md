> - Denne siden er en del av 
>    - [[Mer i dybden]]
>    - [[Liste over alle typene i Grep]]
> - Se også ordliste-oppslag på [[kompetansemål]]
> - English version: [[kompetansemaal|eng_type_kompetansemaal]]

<!-- <br>&#128679; &#128679; &#128679; Denne siden er ikke ferdig...  &#128679; &#128679; &#128679;
-->

<a name="kompetansemaal"></a>
# 1. kompetansemaal
###### Beskrivelse 
digital representasjon i Grep av et kompetansemål i en læreplan etter Kunnskapsløftet (LK06)

**Merknad:** Teknisk utgave i Grep av overbegrepet [[udir:Kompetansemaal|udir_Kompetansemaal]] (Greps forslag, ikke implementert teknisk).

Forekomster av denne grep-typen: Se <a href="https://data.udir.no/kl06/v201906/kompetansemaal">json-array</a>.

Se også: [kompetansemaal_lk20](type_kompetansemaal_lk20)

###### Attributter, kompetansemaal

<table>
<tr><th>Attributt</th>
    <th>Type</th>
    <th>Beskrivelse</th>
    <th>Multiplisitet</th>
</tr>
<tr>
    <td>id</td>
    <td>UUID</td>
    <td>Globalt unik identifikator for kompetansemålet</td>
    <td>1</td>
</tr>
<tr>
    <td>kode</td>
    <td>String</td>
    <td>Lokalt unik identifikator for kompetansemålet</td>
    <td>1</td>
</tr>
<tr>
    <td>uri</td>
    <td>URI</td>
    <td>Globalt unik URL-basert identifikator for kompetansemålet</td>
    <td>1</td>
</tr>
<tr>
    <td>url-data</td>
    <td>URI</td>
    <td>Unik URL-basert lenke til detaljert informasjon om kompetansemålet</td>
    <td>1</td>
</tr>
<tr>
    <td>tittel</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">språkversjonert forskriftstekst</a></td>
    <td>Tittel på kompetansemålet</td><td>1..*</td></tr>
<tr>
    <td>grep-type</td>
    <td>URI</td>
    <td>Angir typen til "kompetansemaal"</td>
    <td>1</td>
</tr>
<tr>
    <td>status</td>
    <td>URI</td>
    <td>Angir om kompetansemålet er "publisert" (er gjeldende/gyldig) eller "utgått"</td>
    <td>1</td>
</tr>
<tr>
    <td>sist-endret</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td>
    <td>Angir når det sist ble gjort endringer i datagrunnlaget til kompetansemålet</td>
    <td>1</td>
</tr>
<tr>
    <td>laereplan-referanser</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td>
    <td>Referanse til ett objekt(er) (av typen [[laereplan|type_laereplan]]) for å angi hvilken læreplan kompetansemålet tilhører</td>
    <td>1..*</td>
</tr>
</table>