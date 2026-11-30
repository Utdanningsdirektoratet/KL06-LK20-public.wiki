> - Denne siden er en del av 
>    - [[Mer i dybden]]
>    - [[Liste over alle typene i Grep]]
> - Se også ordliste-oppslag på [[fagkategori]]
> - English version: [[fagkategori|eng_type_fagkategori]]

<a name="fagkategori"></a>
# 1. fagkategori
###### Beskrivelse 
faglig innholdskategori for statistisk bruk, som grupperer fagområder

**Merknad:** Eksempel: Estetiske fag. Fagområdene ligger under fagkategoriene (se egenskapen «fagkategori»).

Forekomster av denne grep-typen: Se <a href="https://data.udir.no/kl06/v201906/fagkategorier">json-array</a>.

###### Attributter, fagkategori

<table>
<tr><th>Attributt</th>
    <th>Type</th>
    <th>Beskrivelse</th>
    <th>Multiplisitet</th>
</tr>

<tr><td>id</td>
    <td>UUID</td>
    <td>Globalt unik identifikator for fagkategorien</td>
    <td>1</td>
</tr>
<tr><td>kode</td>
    <td>String</td>
    <td>Lokalt unik identifikator for fagkategorien</td>
    <td>1</td>
</tr>
<tr><td>url-data</td>
    <td>URI</td>
    <td>Unik URL-basert lenke til detaljert informasjon om fagkategorien</td>
    <td>1</td>
</tr>
<tr><td>uri</td>
    <td>URI</td>
    <td>Unik URL-basert identifikator for fagkategorien</td>
    <td>1</td>
</tr>
<tr><td>tittel</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>Fagkategoriens tittel</td>
    <td>1..*</td>
</tr>
<tr><td>grep-type</td>
    <td>URI</td>
    <td>Angir typen til "fagkategori"</td>
    <td>1</td>
</tr>
<tr><td>status</td>
    <td>URI</td>
    <td>Angir om fagkategorien er "publisert" (er gjeldende/gyldig) eller "utgått"</td>
    <td>1</td>
</tr>
<tr><td>sist-endret</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td>
    <td>Angir når det sist ble gjort endringer i datagrunnlaget til fagkategorien</td>
    <td>1</td>
</tr>
</table>