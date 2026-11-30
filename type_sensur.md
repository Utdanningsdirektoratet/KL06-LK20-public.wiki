> - Denne siden er en del av 
>    - [[Mer i dybden]]
>    - [[Liste over alle typene i Grep]]
> - Se også ordliste-oppslag på [[sensur]]
> - English version: [[sensur|eng_type_sensur]]

<a name="sensur"></a>
# 1. sensur
###### Beskrivelse | Description
- @no angivelse av om sensuren av en eksamen fastsettes og administreres sentralt av Utdanningsdirektoratet eller lokalt av kommunen eller fylkeskommunen
- @en indication of whether the grading of an examination is set and administered centrally by the Norwegian Directorate for Education and Training or locally by the municipality or county authority

**Merknad:** Kilde: opplæringsforskrifta § 9-26 (Utdanningsdirektoratet fastsetter sensurordningene ved sentralt gitt eksamen; kommunen eller fylkeskommunen gjennomfører sensur ved lokalt gitt eksamen) og § 9-33. Brukes som egenskap på fagkode.

Forekomster av denne grep-typen: Se <a href="https://data.udir.no/kl06/v201906/sensur">json-array</a>.

###### Eksempel
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/sensur/sensur_lokal
```
Svaret (forkortet, «…» markerer utelatt innhold):
```json
{
  "kode": "sensur_lokal",
  "uri": "http://psi.udir.no/kl06/sensur_lokal",
  "url-data": "https://data.udir.no/kl06/v201906/sensur/sensur_lokal",
  "beskrivelse": [
    {
      "spraak": "default",
      "verdi": "Lokal"
    },
    "…"
  ],
  "grep-type": "http://psi.udir.no/ontologi/kl06/sensur",
  "status": "https://data.udir.no/kl06/v201906/status/status_publisert",
  …
}
```

###### I SPARQL
Grep-typen er `u:sensur` (`http://psi.udir.no/ontologi/kl06/sensur`). De ti første forekomstene:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?kode ?beskrivelse WHERE {
  ?x a u:sensur ;
     u:kode ?kode .
  OPTIONAL { ?x u:beskrivelse ?beskrivelse FILTER(lang(?beskrivelse) = "default") }
} ORDER BY ?kode LIMIT 10
```
Se [Greps SPARQL-tjeneste](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste) for hvordan du kjører spørringen.

###### Attributter, sensur

<table>
<tr><th>Attributt</th>
    <th>Type</th>
    <th>Beskrivelse</th>
    <th>Multiplisitet</th>
</tr>

<tr><td>id</td>
    <td>UUID</td>
    <td>Globalt unik identifikator for sensur-forekomsten</td>
    <td>1</td>
</tr>
<tr><td>kode</td>
    <td>String</td>
    <td>Lokalt unik identifikator for sensur-forekomsten</td>
    <td>1</td>
</tr>
<tr><td>uri</td>
    <td>URI</td>
    <td>Unik URL-basert identifikator for sensur-forekomsten</td>
    <td>1</td>
</tr>
<tr><td>url-data</td>
    <td>URI</td>
    <td>Unik URL-basert lenke til detaljert informasjon om sensur-forekomsten</td>
    <td>1</td>
</tr>
<tr><td>beskrivelse</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>sensur-forekomstens tittel</td>
    <td>1..*</td>
</tr>
<tr><td>kortform</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>sensur-forekomstens kortform av tittel (foreløpig ikke i bruk)</td>
    <td>0..*</td>
</tr>
<tr><td>grep-type</td>
    <td>URI</td>
    <td>Angir typen til "sensur"</td>
    <td>1</td>
</tr>
<tr><td>sist-endret</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td>
    <td>Angir når det sist ble gjort endringer i datagrunnlaget til sensur-forekomsten</td>
    <td>1</td>
</tr>

<tr><td>gyldig-fra</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td><td>Egenskap for sensur for å angi fra hvilken dato den er gyldig</td><td>0..1</td></tr>

<tr><td>gyldig-til</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td><td>Egenskap for sensur for å angi siste dato den er gyldig</td><td>0..1</td></tr>

<tr>
    <td>rekkefoelge</td>
    <td>Int</td>
    <td>Angir plass i rekkefølgen når elementet listes sammen med andre av samme type</td>
    <td>1</td>
</tr>
<tr>
    <td>status</td>
    <td>URI</td>
    <td>Angir om sensur er "publisert" (er gjeldende/gyldig) eller "utgått"</td>
    <td>1</td>
</tr>
</table>