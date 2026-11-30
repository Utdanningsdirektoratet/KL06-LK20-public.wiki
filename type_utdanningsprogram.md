> - Denne siden er en del av 
>    - [[Mer i dybden]]
>    - [[Liste over alle typene i Grep]]
> - Se også ordliste-oppslag på [[utdanningsprogram]]
> - English version: [[utdanningsprogram|eng_type_utdanningsprogram]]

<!-- <br>&#128679; &#128679; &#128679; Denne siden er ikke ferdig...  &#128679; &#128679; &#128679;
-->

<a name="utdanningsprogram"></a>
# 1. utdanningsprogram
###### Beskrivelse 
utdanningsløp i videregående opplæring som fører fram til studiekompetanse eller yrkeskompetanse, fagbrev eller svennebrev

**Merknad:** Kilde: Rundskriv Udir-1 for et gitt år.

Forekomster av denne grep-typen: Se <a href="https://data.udir.no/kl06/v201906/utdanningsprogram">json-array</a>.

###### Eksempel
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/utdanningsprogram/BA
```
Svaret (forkortet, «…» markerer utelatt innhold):
```json
{
  "kode": "BA",
  "uri": "http://psi.udir.no/kl06/BA",
  "url-data": "https://data.udir.no/kl06/v201906/utdanningsprogram/BA",
  "tittel": [
    {
      "spraak": "default",
      "verdi": "Bygg- og anleggsteknikk"
    },
    "…"
  ],
  "grep-type": "http://psi.udir.no/ontologi/kl06/utdanningsprogram",
  "status": "https://data.udir.no/kl06/v201906/status/status_publisert",
  "kortform": [
    {
      "spraak": "default",
      "verdi": "Bygg- og anleggsteknikk"
    },
    "…"
  ],
  "type-utdanningsprogram": {
    "url-data": "https://data.udir.no/kl06/v201906/utdanningsprogramtype/utdanningsprogramtype_yrkesfaglig"
  },
  "foerste-semester": {
    "url-data": "https://data.udir.no/kl06/v201906/semester/semester_hoest_2006"
  },
  …
}
```

###### I SPARQL
Grep-typen er `u:utdanningsprogram` (`http://psi.udir.no/ontologi/kl06/utdanningsprogram`). De ti første forekomstene:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?kode ?tittel WHERE {
  ?x a u:utdanningsprogram ;
     u:kode ?kode .
  OPTIONAL { ?x u:tittel ?tittel FILTER(lang(?tittel) = "default") }
} ORDER BY ?kode LIMIT 10
```
Se [Greps SPARQL-tjeneste](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste) for hvordan du kjører spørringen.

###### Attributter, utdanningsprogram

<table>
<tr><th>Attributt</th>
    <th>Type</th>
    <th>Beskrivelse</th>
    <th>Multiplisitet</th>
</tr>
<tr>
    <td>id</td>
    <td>URI</td>
    <td>Globalt unik identifikator for utdanningsprogrammet</td>
    <td>1</td>
</tr>
<tr>
    <td>kode</td>
    <td>String</td>
    <td>Lokalt unik identifikator for utdanningsprogrammet</td>
    <td>1</td>
</tr>
<tr>
    <td>uri</td>
    <td>URI</td>
    <td>Globalt unik URL-basert identifikator for utdanningsprogrammet</td>
    <td>1</td>
</tr>
<tr>
    <td>url-data</td>
    <td>URI</td>
    <td>Unik URL-basert lenke til detaljert informasjon om utdanningsprogrammet</td>
    <td>1</td>
</tr>
<tr>
    <td>tittel</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>Utdanningsprogrammets tittel</td>
    <td>1..*</td>
</tr>
<tr>
    <td>grep-type</td>
    <td>URI</td>
    <td>Angir typen til "utdanningsprogram"</td>
    <td>1</td>
</tr>
<tr>
    <td>status</td>
    <td>URI</td>
    <td>Angir om utdanningsprogrammet er "publisert" (er gjeldende/gyldig) eller "utgått"</td>
    <td>1</td>
</tr>
<tr>
    <td>tidligere-navn</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td>
    <td>Referanse(r) til objekt(er) (av typen [[tidligere-navn|type_tidligere_navn]]) for å angi tidligere versjon av "tittel"</td>
    <td>0..*</td>
</tr>
<tr>
    <td>sist-endret</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td>
    <td>Angir når det sist ble gjort endringer i datagrunnlaget til utdanningsprogrammet</td>
    <td>1</td>
</tr>
<tr>
    <td>kortform</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>Kortform av utdanningsprogrammets tittel</td>
    <td>1..*</td>
</tr>
<tr>
    <td>type-utdanningsprogram</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#251-referansevariant-uten-egentlig-type">Referanseobjekt</a></td>
    <td>Egenskap for utdanningsprogram for å angi om utdanningsprogrammet enten er Studieforberedende utdanningsprogram eller Yrkesfaglig utdanningsprogram.<br>
    Se <a href="https://sparql-data.udir.no/repositories/201906?query=PREFIX%20u%3A%20%3Chttp%3A%2F%2Fpsi.udir.no%2Fontologi%2Fkl06%2F%3E%0APREFIX%20d%3A%20%3Chttp%3A%2F%2Fpsi.udir.no%2Fkl06%2F%3E%0Aselect%20distinct%20%3Fo%20where%20%7B%20%0A%20%20%20%20%3Fs%20u%3Atype-utdanningsprogram%20%3Fo%0A%7D">sparql-spørring med tilgjengelige uri-verdier</a></td>
    <td>1</td>
</tr>
<tr>
    <td>tilleggsopplysninger</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>Egenskap for utdanningsprogram for å angi administrativ tilleggsinformasjon</td>
    <td>0..*</td>
</tr>
<tr>
    <td>erstatter</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td>
    <td>Referanse(r) til objekt(er) (av typen [[utdanningsprogram|type_utdanningsprogram]]) for å angi hvilke(t) utdanningsprogram dette erstatter</td>
    <td>0..*</td>
</tr>
<tr>
    <td>erstattes-av</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td>
    <td>Referanse(r) til objekt(er) (av typen [[utdanningsprogram|type_utdanningsprogram]]) for å angi hvilke(t) utdanningsprogram dette erstattes-av</td>
    <td>0..*</td>
</tr>
<tr>
    <td><a href="foerste-semester">foerste-semester</a></td>
    <td>Objekt</a></td>
    <td>Referanse til objekt (av typen [[semester|type_semester]]) for å angi fra når utdanningsprogrammet er gyldig</td>
    <td>1</td>
</tr>
<tr>
    <td><a href="siste-semester">siste-semester</a></td>
    <td>Objekt</a></td>
    <td>Referanse til objekt (av typen [[semester|type_semester]]) for å angi til når utdanningsprogram er gyldig</td>
    <td>0..1</td>
</tr>
</table>