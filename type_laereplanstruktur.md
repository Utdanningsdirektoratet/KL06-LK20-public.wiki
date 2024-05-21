> - Denne siden er en del av 
>    - [[Mer i dybden]]
>    - [[Liste over alle typene i Grep]]
> - Se også ordliste-oppslag på [[laereplanstruktur]]

<a name="laereplanstruktur"></a>
# Læreplanstruktur
###### Beskrivelse | Description
- @no Egenskap for læreplan (lk20) for å angi om hvilken struktur den følger (foreløpig) enten "vanlig" (strukturert etter årstrinn/fag) eller "modulstrukturert" (strukturert etter angitte moduler).
- @en Curriculum element (lk20) to indicate which structure it follows (currently) either "regular" (structured by year level/subject) or "module structured" (structured by specified modules).

Forekomster av denne grep-typen: Se <a href="https://data.udir.no/kl06/v201906/laereplanstruktur">json-array</a>.

###### Attributter, laereplanstruktur

<table>
<tr><th>Attributt</th>
    <th>Type</th>
    <th>Beskrivelse</th>
    <th>Multiplisistet</th>
</tr>

<tr><td>id</td>
    <td>UUID</td>
    <td>Globalt unik identifikator for laereplanstruktur</td>
    <td>1</td>
</tr>
</tr>
<tr><td>kode</td>
    <td>String</td>
    <td>Lokalt unik identifikator for laereplanstruktur</td>
    <td>1</td>
</tr>
</tr>
<tr><td>uri</td>
    <td>URI</td>
    <td>Unik URL-basert identifikator for laereplanstruktur</td>
    <td>1</td>
</tr>
<tr><td>url-data</td>
    <td>URI</td>
    <td>Unik URL-basert lenke til detaljert informasjon om laereplanstruktur</td>
    <td>1</td>
</tr>
</tr>
<tr><td>tittel</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>laereplanstruktur-elementets tittel</td>
    <td>1..*</td>
</tr>
<tr><td>grep-type</td>
    <td>URI</td>
    <td>Angir typen til "laereplanstruktur"</td>
    <td>1</td>
</tr>
</tr>
<tr><td>sist-endret</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td>
    <td>Angir når det sist ble gjort endringer i datagrunnlaget til laereplanstruktur-elementet</td>
    <td>1</td>
</tr>
<tr>
    <td>rekkefoelge</td>
    <td>Int</td>
    <td>Angir plass i rekkefølgen når elementet listes sammen med andre av samme type</td>
    <td>1</td>
</tr>
</table>

###### Noen kommentarer knyttet til læreplanstruktur:
> Se også [[GREPF-2141]] (2023.11.15) "laereplanstruktur" på siden [[videreutvikling]]

Denne elementtypen ble opprettet i forbindelse med arbeidet med med [[modulstrukturerte læreplaner]] i samarbeid med HK-dir. Dette for å skille mellom disse, og de læreplanene vi allerede kjenner til.

Navnet på det elementet som har fått koden "laerplanstruktur_1", "Vanlig" , er kanskje ikke verdens beste. Derfor har vi også lagt vekt på at kodene er nummererte, slik at titlene kan endre seg (hvis behov). Ting som "vanlig" eller "normalt" har en tendens til å få en slags verdibasert konnotasjon, og veies ofte opp mot det motsatte ("uvanlig" eller "unormalt"). Det er ikke tilsiktet, så tolk det i beste mening!

