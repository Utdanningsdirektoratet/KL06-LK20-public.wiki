> - Denne siden er en del av 
>    - [[Mer i dybden]]
>    - [[Liste over alle typene i Grep]]
> - Se også ordliste-oppslag på [[språk]]
> - English version: [[spraak|eng_type_spraak]]

<!-- <br>&#128679; &#128679; &#128679; Denne siden er ikke ferdig...  &#128679; &#128679; &#128679;
-->

<a name="spraak"></a>
# 1. spraak
###### Beskrivelse 
digital representasjon i Grep av et språk eller en målform som en læreplan er tilgjengelig på, eller som tekst i Grep er skrevet på, identifisert med ISO 639-kode

**Merknad:** Instanser: bokmål (nob), nynorsk (nno), nordsamisk (sme), sørsamisk (sma), lulesamisk (smj), engelsk (eng), fransk (fra), tysk (deu), spansk (spa) og italiensk (ita). Per i dag brukes bare nob, nno, eng, sme, sma og smj i «tilgjengelige-spraak» på læreplaner.

Forekomster av denne grep-typen: Se <a href="https://data.udir.no/kl06/v201906/spraak">json-array</a>.

###### Eksempel
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/spraak/nob
```
Svaret (forkortet, «…» markerer utelatt innhold):
```json
{
  "kode": "nob",
  "uri": "http://psi.udir.no/kl06/nob",
  "url-data": "https://data.udir.no/kl06/v201906/spraak/nob",
  "tittel": [
    {
      "spraak": "default",
      "verdi": "Bokmål"
    },
    "…"
  ],
  "grep-type": "http://psi.udir.no/ontologi/kl06/spraak",
  "status": "https://data.udir.no/kl06/v201906/status/status_publisert",
  …
}
```

###### I SPARQL
Grep-typen er `u:spraak` (`http://psi.udir.no/ontologi/kl06/spraak`). De ti første forekomstene:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?kode ?tittel WHERE {
  ?x a u:spraak ;
     u:kode ?kode .
  OPTIONAL { ?x u:tittel ?tittel FILTER(lang(?tittel) = "default") }
} ORDER BY ?kode LIMIT 10
```
Se [Greps SPARQL-tjeneste](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste) for hvordan du kjører spørringen.

###### Attributter, spraak

<table>
<tr><th>Attributt</th>
    <th>Type</th>
    <th>Beskrivelse</th>
    <th>Multiplisitet</th>
</tr>
<tr>
    <td>id</td>
    <td>URI</td>
    <td>Globalt unik identifikator for språket (en URI, f.eks. <code>http://psi.oasis-open.org/iso/639/#nob</code>)</td>
    <td>1</td>
</tr>
<tr>
    <td>kode</td>
    <td>String</td>
    <td>Lokalt unik identifikator for språket</td>
    <td>1</td>
</tr>
<tr>
    <td>uri</td>
    <td>URI</td>
    <td>Globalt unik URL-basert identifikator for språket</td>
    <td>1</td>
</tr>
<tr>
    <td>url-data</td>
    <td>URI</td>
    <td>Unik URL-basert lenke til detaljert informasjon om språket</td>
    <td>1</td>
</tr>
<tr>
    <td>kortform</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>Kortform av språkets tittel (for tiden ikke i bruk, så arrayet er tomt)</td>
    <td>0..*</td>
</tr>
<tr>
    <td>tittel</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>Språkets tittel</td>
    <td>1..*</td>
</tr>
<tr>
    <td>grep-type</td>
    <td>URI</td>
    <td>Angir typen til "spraak"</td>
    <td>1</td>
</tr>
<tr>
    <td>status</td>
    <td>URI</td>
    <td>Angir om språket er "publisert" (er gjeldende/gyldig) eller "utgått"</td>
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
    <td>Egenskap for spraak for å angi fra hvilken dato den er gyldig</td>
    <td>0..1</td>
</tr>
<tr>
    <td>gyldig-til</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td>
    <td>Egenskap for spraak for å angi siste dato den er gyldig</td>
    <td>0..1</td>
</tr>
<tr>
    <td>sist-endret</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td>
    <td>Angir når det sist ble gjort endringer i datagrunnlaget til spraak</td>
    <td>1</td>
</tr>
</table>