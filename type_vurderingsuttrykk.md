> - Denne siden er en del av 
>    - [[Mer i dybden]]
>    - [[Liste over alle typene i Grep]]
> - Se også ordliste-oppslag på [[vurderingsuttrykk]]
> - English version: [[vurderingsuttrykk|eng_type_vurderingsuttrykk]]

<a name="vurderingsuttrykk"></a>
# 1. vurderingsuttrykk
###### Beskrivelse 
uttrykksform for vurdering i et fag: tallkarakter eller annet uttrykk

**Merknad:** Eksempler: bestått/ikke bestått, godkjent/ikke godkjent, deltatt, måloppnåelse.

Forekomster av denne grep-typen: Se <a href="https://data.udir.no/kl06/v201906/vurderingsuttrykk">json-array</a>.

###### Eksempel
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/vurderingsuttrykk/vurderingsuttrykk_bestaatt_meget_godt_bestaatt_ikke_bestaatt
```
Svaret (forkortet, «…» markerer utelatt innhold):
```json
{
  "kode": "vurderingsuttrykk_bestaatt_meget_godt_bestaatt_ikke_bestaatt",
  "uri": "http://psi.udir.no/kl06/vurderingsuttrykk_bestaatt_meget_godt_bestaatt_ikke_bestaatt",
  "url-data": "https://data.udir.no/kl06/v201906/vurderingsuttrykk/vurderingsuttrykk_bestaatt_meget_godt_bestaatt_ikke_bestaa…",
  "tittel": [
    {
      "spraak": "default",
      "verdi": "Bestått meget godt/Bestått/Ikke bestått"
    },
    "…"
  ],
  "grep-type": "http://psi.udir.no/ontologi/kl06/vurderingsuttrykk",
  "status": "https://data.udir.no/kl06/v201906/status/status_publisert",
  …
}
```

###### I SPARQL
Grep-typen er `u:vurderingsuttrykk` (`http://psi.udir.no/ontologi/kl06/vurderingsuttrykk`). De ti første forekomstene:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?kode ?tittel WHERE {
  ?x a u:vurderingsuttrykk ;
     u:kode ?kode .
  OPTIONAL { ?x u:tittel ?tittel FILTER(lang(?tittel) = "default") }
} ORDER BY ?kode LIMIT 10
```
Se [Greps SPARQL-tjeneste](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste) for hvordan du kjører spørringen.

###### Attributter, vurderingsuttrykk

<table>
<tr><th>Attributt</th>
    <th>Type</th>
    <th>Beskrivelse</th>
    <th>Multiplisitet</th>
</tr>

<tr><td>id</td>
    <td>UUID</td>
    <td>Globalt unik identifikator for vurderingsuttrykket</td>
    <td>1</td>
</tr>
<tr><td>kode</td>
    <td>String</td>
    <td>Lokalt unik identifikator for vurderingsuttrykket</td>
    <td>1</td>
</tr>
<tr><td>uri</td>
    <td>URI</td>
    <td>Unik URL-basert identifikator for vurderingsuttrykket</td>
    <td>1</td>
</tr>
<tr><td>url-data</td>
    <td>URI</td>
    <td>Unik URL-basert lenke til detaljert informasjon om vurderingsuttrykket</td>
    <td>1</td>
</tr>
<tr><td>tittel</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>vurderingsuttrykkets tittel</td>
    <td>1..*</td>
</tr>
<tr><td>grep-type</td>
    <td>URI</td>
    <td>Angir typen til "vurderingsuttrykk"</td>
    <td>1</td>
</tr>
<tr><td>status</td>
    <td>URI</td>
    <td>Angir om vurderingsuttrykket er "publisert" (er gjeldende/gyldig) eller "utgått"</td>
    <td>1</td>
</tr>
<tr><td>sist-endret</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td>
    <td>Angir når det sist ble gjort endringer i datagrunnlaget til vurderingsuttrykket</td>
    <td>1</td>
</tr>
<tr><td>kortform</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>Kortform av tittel (for tiden ikke i bruk, så arrayet er tomt)</td>
    <td>0..*</td>
</tr>
<tr><td>gyldig-fra</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td>
    <td>Egenskap for vurderingsuttrykk for å angi fra hvilken dato det er gyldig</td>
    <td>0..1</td>
</tr>
<tr><td>gyldig-til</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td>
    <td>Egenskap for vurderingsuttrykk for å angi siste dato det er gyldig</td>
    <td>0..1</td>
</tr>
<tr><td>rekkefoelge</td>
    <td>Int</td>
    <td>Angir plass i rekkefølgen når elementet listes sammen med andre av samme type</td>
    <td>1</td>
</tr>
<tr><td>tillatte-uttrykk</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td>
    <td>Referanse(r) til objekter (av typen [[karakter|type_karakter]]) som angir hvilke karakteruttrykk som kan brukes for dette vurderingsuttrykket (se [[GREPF-2074]]). Redaksjonelt er egenskapen lagt til rette for flere vurderingsuttrykk, men foreløpig har bare ett fått verdier (<code>vurderingsuttrykk_maaloppnaaelse</code>: lav, middels og høy måloppnåelse). De øvrige har tomt array</td>
    <td>0..*</td>
</tr>
</table>