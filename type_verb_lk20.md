> - Denne siden er en del av 
>    - [[Mer i dybden]]
>    - [[Liste over alle typene i Grep]]
> - Se også ordliste-oppslag på [[verb]]

<!-- <br>&#128679; &#128679; &#128679; Denne siden er ikke ferdig...  &#128679; &#128679; &#128679;
-->

<a name="verb_lk20"></a>
# 1. verb_lk20
###### Beskrivelse 
Bestanddel av læreplan som uttrykker anvendelse av kunnskaper og ferdigheter. I læreplanvisningen på udir.no er dette implementert slik at disse elementene opptrer som ordforklaring til forekomster av utvalgte verb i læreplanens kompetansemål. <a href="https://data.udir.no/kl06/v201906/verb-lk20">Se liste over forekomster av verb_lk20</a>.

###### Attributter, verb_lk20

<table>
<tr>
<tr><th>Attributt</th>
    <th>Type</th>
    <th>Beskrivelse</th>
    <th>Multiplisistet</th>
</tr>
<tr>
    <td>beskrivelse</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>Beskrivende tekst som forklarer hva verbet betyr i kontekst av læreplanen.</td>
    <td>1..*</td>
</tr>
<tr>
    <td><a name="globalt-verb"></a>globalt-verb</td>
    <td>Boolean</td>
    <td>Angir om beskrivelsesteksten er gyldig ("true") for alle av typen laereplan_lk20. Hvis "false", betyr det at berksrivelsen kun gjelder i kontekst av læreplanen som er angitt i attributtet "<a href="#tilhoerer-laereplan">tilhoerer-laereplan</a>"</td>
    <td>1</td>
</tr>
<tr>
    <td>id</td>
    <td>UUID</td>
    <td>Globalt unik identifikator for det tverrfaglige temaet</td>
    <td>1</td>
</tr>
<tr>
    <td>kode</td>
    <td>String</td>
    <td>Lokalt unik identifikator for det tverrfaglige temaet</td>
    <td>1</td>
</tr>
<tr>
    <td>uri</td>
    <td>URI</td>
    <td>Globalt unik URL-basert identifikator for det tverrfaglige temaet</td>
    <td>1</td>
</tr>
<tr>
    <td>url-data</td>
    <td>URI</td>
    <td>Unik URL-basert lenke til detaljert informasjon om det tverrfaglige temaet</td>
    <td>1</td>
</tr>
<tr>
    <td>tittel</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>Det tverrfaglige temaets tittel</td>
    <td>1..*</td>
</tr>
<tr>
    <td>grep-type</td>
    <td>URI</td>
    <td>Angir typen til "tverrfaglig_tema_lk20"</td>
    <td>1</td>
</tr>
<tr>
    <td>status</td>
    <td>URI</td>
    <td>Angir om det tverrfaglige temaet er "publisert" (er gjeldende/gyldig) eller "utgått"</td>
    <td>1</td>
</tr>
<tr>
    <td>sist-endret</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td><td>Angir når det sist ble gjort endringer i datagrunnlaget til det tverrfaglige temaet</td>
    <td>1</td>
</tr>
<tr>
    <td><a name="tilhoerer-laereplan"></a>tilhoerer-laereplan</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Referanseobjekt</a></td>
    <td>Referanse til objekt av typen [[laereplan_lk20|type_laereplan_lk20]] for å angi hvilken læreplan verb-beskrivelsen gjelder for der egenskapen "<a href="#globalt-verb">globalt-verb</a>" er satt til "false". Hvis "true", får "tilhoerer-laereplan" verdien "null".</td>
    <td>1</td>
<tr>
    <td>rekkefoelge</td>
    <td>Int</td>
    <td>Angir plass i rekken når dette listes sammen med andre verb. Verb som har verdien "true" på egenskapen "<a href="#globalt-verb">globalt-verb</a>" utgjør en liste med rekkefølge fra (p.t.) 1 til 18, mens verb der globalt-verb er satt til "false", får en egen læreplanspesifikk rekkefølge-serie for verbene innad i læreplanen.</td>
    <td>1</td>
</tr>
</tr>
</table>