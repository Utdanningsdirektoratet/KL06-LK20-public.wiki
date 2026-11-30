> - Denne siden er en del av 
>    - [[Mer i dybden]]
>    - [[Liste over alle typene i Grep]]
> - Se også ordliste-oppslag på [[ordforklaring]]
> - English version: [[ordforklaring_lk20|eng_type_ordforklaring_lk20]]

<!-- <br>&#128679; &#128679; &#128679; Denne siden er ikke ferdig...  &#128679; &#128679; &#128679;
-->

<a name="ordforklaring_lk20"></a>
# 1. ordforklaring_lk20
###### Beskrivelse 
pedagogisk tekst skrevet av læreplanforfatterne eller de som forvalter læreplanen, for å forklare et ord eller uttrykk i læreplanen<br>
Merk at dette er en ny type som ble innført til Kunnskapsløftet LK20, fagfornyelsen.

**Merknad:** Ordforklaringer er ikke en del av forskriftsteksten. Typen ble innført med LK20. Begrepet finnes bare i LK20, og har derfor ikke noe felles overbegrep.

Forekomster av denne grep-typen: Se <a href="https://data.udir.no/kl06/v201906/ordforklaringer-lk20">json-array</a>.

###### Eksempel
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/ordforklaringer-lk20/OF9
```
Svaret (forkortet, «…» markerer utelatt innhold):
```json
{
  "kode": "OF9",
  "uri": "http://psi.udir.no/kl06/OF9",
  "url-data": "https://data.udir.no/kl06/v201906/ordforklaringer-lk20/OF9",
  "tittel": [
    {
      "spraak": "default",
      "verdi": "Kroppslig læring"
    },
    "…"
  ],
  "beskrivelse": [
    {
      "spraak": "default",
      "verdi": "<p>Kroppslig læring betyr at læringen skjer i hele kroppen, i hele mennesket og mellom mennesker sosialt og ro…"
    },
    "…"
  ],
  "grep-type": "http://psi.udir.no/ontologi/kl06/ordforklaring_lk20",
  "status": "https://data.udir.no/kl06/v201906/status/status_publisert",
  "tilhoerer-laereplan": {
    "kode": "MDD02-02",
    "url-data": "https://data.udir.no/kl06/v201906/laereplaner-lk20/MDD02-02",
    "tittel": "Læreplan i bevegelse"
  },
  …
}
```

###### I SPARQL
Grep-typen er `u:ordforklaring_lk20` (`http://psi.udir.no/ontologi/kl06/ordforklaring_lk20`). De ti første forekomstene:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?kode ?tittel WHERE {
  ?x a u:ordforklaring_lk20 ;
     u:kode ?kode .
  OPTIONAL { ?x u:tittel ?tittel FILTER(lang(?tittel) = "default") }
} ORDER BY ?kode LIMIT 10
```
Se [Greps SPARQL-tjeneste](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste) for hvordan du kjører spørringen.

###### Attributter, ordforklaring_lk20

<table>
<tr><th>Attributt</th>
    <th>Type</th>
    <th>Beskrivelse</th>
    <th>Multiplisitet</th>
</tr>
<tr>
    <td>beskrivelse</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>Forklaringsteksten, språkversjonert</td>
    <td>1..*</td>
</tr>
<tr>
    <td>id</td>
    <td>UUID</td>
    <td>Globalt unik identifikator for ordforklaringen</td>
    <td>1</td>
</tr>
<tr>
    <td>kode</td>
    <td>String</td>
    <td>Lokalt unik identifikator for ordforklaringen</td>
    <td>1</td>
</tr>
<tr>
    <td>uri</td>
    <td>URI</td>
    <td>Globalt unik URL-basert identifikator for ordforklaringen</td>
    <td>1</td>
</tr>
<tr>
    <td>url-data</td>
    <td>URI</td>
    <td>Unik URL-basert lenke til detaljert informasjon om ordforklaringen</td>
    <td>1</td>
</tr>
<tr>
    <td>tittel</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>Ordet eller frasen som er forklart i 'beskrivelse', språkversjonert</td>
    <td>1..*</td>
</tr>
<tr>
    <td>grep-type</td>
    <td>URI</td>
    <td>Angir typen til "ordforklaring_lk20"</td>
    <td>1</td>
</tr>
<tr>
    <td>status</td>
    <td>URI</td>
    <td>Angir om ordforklaringen er "publisert" (er gjeldende/gyldig) eller "utgått"</td>
    <td>1</td>
</tr>
<tr>
    <td>sist-endret</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td>
    <td>Angir når det sist ble gjort endringer i datagrunnlaget til ordforklaringen</td>
    <td>1</td>
</tr>
<tr>
    <td>tilhoerer-laereplan</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Referanseobjekt</a></td>
    <td>Referanse til objekt (av typen [[laereplan_lk20|type_laereplan_lk20]]) som angir hvilken læreplan ordforklaringen brukes i</td>
    <td>1</td>
</tr>
<tr>
    <td>rekkefoelge</td>
    <td>Int</td>
    <td>Angir plass i rekken hvis ordforklaringer for læreplanen skal forekomme i en liste</td>
    <td>1</td>
</tr>
</table>