> - Denne siden er en del av 
>    - [[Mer i dybden]]
>    - [[Liste over alle typene i Grep]]
> - Se også ordliste-oppslag på [[eksamensordning]]
> - English version: [[eksamensordning|eng_type_eksamensordning]]

<a name="eksamensordning"></a>
# 1. eksamensordning
###### Beskrivelse 
ordning som i læreplanen for et fag fastsetter hvilken eksamensform eller hvilke eksamensformer eksamen i faget har, og om eksamen omfatter ett eller flere fag

**Merknad:** Kilde: opplæringsforskrifta § 9-28 første ledd («I læreplanen i kvart fag er det fastsett kva form eksamen skal ha, og om eksamen skal dekkje eitt eller fleire fag»). «Og» i en ordning betyr at alle delene avlegges, «eller» at det er et valg, «ev.» at deler kan utgå. «Tverrfaglig» betyr eksamen som omfatter flere fag (jf. § 9-31); hovedmål og sidemål gjelder norsk (jf. § 9-30).

Forekomster av denne grep-typen: Se <a href="https://data.udir.no/kl06/v201906/eksamensordninger">json-array</a>.

###### Eksempel
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/eksamensordninger/eksamensordning_20
```
Svaret (forkortet, «…» markerer utelatt innhold):
```json
{
  "kode": "eksamensordning_20",
  "uri": "http://psi.udir.no/kl06/eksamensordning_20",
  "url-data": "https://data.udir.no/kl06/v201906/eksamensordninger/eksamensordning_20",
  "tittel": [
    {
      "spraak": "default",
      "verdi": "Skriftlig og muntlig-praktisk"
    },
    "…"
  ],
  "grep-type": "http://psi.udir.no/ontologi/kl06/eksamensordning",
  "status": "https://data.udir.no/kl06/v201906/status/status_publisert",
  …
}
```

###### I SPARQL
Grep-typen er `u:eksamensordning` (`http://psi.udir.no/ontologi/kl06/eksamensordning`). De ti første forekomstene:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?kode ?tittel WHERE {
  ?x a u:eksamensordning ;
     u:kode ?kode .
  OPTIONAL { ?x u:tittel ?tittel FILTER(lang(?tittel) = "default") }
} ORDER BY ?kode LIMIT 10
```
Se [Greps SPARQL-tjeneste](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste) for hvordan du kjører spørringen.

###### Attributter, eksamensordning

<table>
<tr><th>Attributt</th>
    <th>Type</th>
    <th>Beskrivelse</th>
    <th>Multiplisitet</th>
</tr>

<tr><td>id</td>
    <td>UUID</td>
    <td>Globalt unik identifikator for eksamensordningen</td>
    <td>1</td>
</tr>
<tr><td>kode</td>
    <td>String</td>
    <td>Lokalt unik identifikator for eksamensordningen</td>
    <td>1</td>
</tr>
<tr><td>uri</td>
    <td>URI</td>
    <td>Unik URL-basert identifikator for eksamensordningen</td>
    <td>1</td>
</tr>
<tr><td>url-data</td>
    <td>URI</td>
    <td>Unik URL-basert lenke til detaljert informasjon om eksamensordningen</td>
    <td>1</td>
</tr>
<tr><td>tittel</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>eksamensordningens tittel</td>
    <td>1..*</td>
</tr>
<tr><td>grep-type</td>
    <td>URI</td>
    <td>Angir typen til "eksamensordning"</td>
    <td>1</td>
</tr>
<tr><td>status</td>
    <td>URI</td>
    <td>Angir om eksamensordningen er "publisert" (er gjeldende/gyldig) eller "utgått"</td>
    <td>1</td>
</tr>
<tr><td>sist-endret</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td>
    <td>Angir når det sist ble gjort endringer i datagrunnlaget til eksamensordningen</td>
    <td>1</td>
</tr>
<tr>
    <td>gyldig-fra</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td>
    <td>Egenskap for eksamensordning for å angi fra hvilken dato den er gyldig</td>
    <td>0..1</td>
</tr>
<tr>
    <td>gyldig-til</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td>
    <td>Egenskap for eksamensordning for å angi siste dato den er gyldig</td>
    <td>0..1</td>
</tr>
<tr>
    <td>kortform</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>Kortform av tittel (for tiden ikke i bruk, så arrayet er tomt)</td>
    <td>0..*</td>
</tr>
<tr>
    <td>rekkefoelge</td>
    <td>Int</td>
    <td>Angir plass i rekkefølgen når elementet listes sammen med andre av samme type</td>
    <td>1</td>
</tr>
</table>