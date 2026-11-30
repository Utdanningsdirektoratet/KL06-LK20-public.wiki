> - Denne siden er en del av 
>    - [[Mer i dybden]]
>    - [[Liste over alle typene i Grep]]
> - Se også ordliste-oppslag på [[laereplanstruktur]]
> - English version: [[laereplanstruktur|eng_type_laereplanstruktur]]

<a name="laereplanstruktur"></a>
# Læreplanstruktur
###### Beskrivelse | Description
- @no måte en læreplan (LK20) er strukturert på: etter årstrinn eller fag (vanlig) eller etter moduler (modulstrukturert)
- @en way in which a curriculum (LK20) is structured: by year level or subject (regular) or by modules (module-structured)

Forekomster av denne grep-typen: Se <a href="https://data.udir.no/kl06/v201906/laereplanstruktur">json-array</a>.

###### Eksempel
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/semester/laereplanstruktur_1
```
Svaret (forkortet, «…» markerer utelatt innhold):
```json
{
  "kode": "laereplanstruktur_1",
  "uri": "http://psi.udir.no/kl06/laereplanstruktur_1",
  "url-data": "https://data.udir.no/kl06/v201906/semester/laereplanstruktur_1",
  "tittel": [
    {
      "spraak": "default",
      "verdi": "Vanlig"
    },
    "…"
  ],
  "grep-type": "http://psi.udir.no/ontologi/kl06/laereplanstruktur",
  "status": "https://data.udir.no/kl06/v201906/status/status_publisert",
  "kortform": [
    {
      "spraak": "default",
      "verdi": "Vanlig"
    },
    "…"
  ],
  …
}
```

###### I SPARQL
Grep-typen er `u:laereplanstruktur` (`http://psi.udir.no/ontologi/kl06/laereplanstruktur`). De ti første forekomstene:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?kode ?tittel WHERE {
  ?x a u:laereplanstruktur ;
     u:kode ?kode .
  OPTIONAL { ?x u:tittel ?tittel FILTER(lang(?tittel) = "default") }
} ORDER BY ?kode LIMIT 10
```
Se [Greps SPARQL-tjeneste](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste) for hvordan du kjører spørringen.

###### Attributter, laereplanstruktur

<table>
<tr><th>Attributt</th>
    <th>Type</th>
    <th>Beskrivelse</th>
    <th>Multiplisitet</th>
</tr>

<tr><td>id</td>
    <td>UUID</td>
    <td>Globalt unik identifikator for laereplanstruktur</td>
    <td>1</td>
</tr>
<tr><td>kode</td>
    <td>String</td>
    <td>Lokalt unik identifikator for laereplanstruktur</td>
    <td>1</td>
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
<tr>
    <td>gyldig-fra</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td>
    <td>Egenskap for laereplanstruktur for å angi fra hvilken dato den er gyldig</td>
    <td>0..1</td>
</tr>
<tr>
    <td>gyldig-til</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td>
    <td>Egenskap for laereplanstruktur for å angi siste dato den er gyldig</td>
    <td>0..1</td>
</tr>
<tr>
    <td>status</td>
    <td>URI</td>
    <td>Angir om laereplanstruktur er "publisert" (er gjeldende/gyldig) eller "utgått"</td>
    <td>1</td>
</tr>
<tr>
    <td>kortform</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>Kortform av tittel</td>
    <td>1..*</td>
</tr>
</table>

###### Noen kommentarer knyttet til læreplanstruktur:
> Se også [[GREPF-2141]] (2023.11.15) "laereplanstruktur" på siden [[videreutvikling]]

Denne elementtypen ble opprettet i forbindelse med arbeidet med med [[modulstrukturerte læreplaner]] i samarbeid med HK-dir. Dette for å skille mellom disse, og de læreplanene vi allerede kjenner til.

Navnet på det elementet som har fått koden "laereplanstruktur_1", "Vanlig" , er kanskje ikke verdens beste. Derfor har vi også lagt vekt på at kodene er nummererte, slik at titlene kan endre seg (hvis behov). Ting som "vanlig" eller "normalt" har en tendens til å få en slags verdibasert konnotasjon, og veies ofte opp mot det motsatte ("uvanlig" eller "unormalt"). Det er ikke tilsiktet, så tolk det i beste mening!

