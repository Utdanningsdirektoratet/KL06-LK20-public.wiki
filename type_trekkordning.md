> - Denne siden er en del av 
>    - [[Mer i dybden]]
>    - [[Liste over alle typene i Grep]]
> - Se også ordliste-oppslag på [[trekkordning]]
> - English version: [[trekkordning|eng_type_trekkordning]]

<a name="trekkordning"></a>
# 1. trekkordning
###### Beskrivelse 
ordning som i læreplanen for et fag fastsetter om bare noen elever trekkes ut til eksamen, om alle kandidatene har eksamen, eller om det ikke er ordinær eksamen

**Merknad:** Kilde: opplæringsforskrifta § 9-28 første ledd («Det er også fastsett i læreplanen i kvart fag om det skal trekkjast ut berre nokre elevar til eksamen, eller om alle kandidatane skal ha eksamen i faget»). Instanser: trekkfag (bare noen trekkes ut), obligatorisk (alle), ingen eksamen, og bare særskilt eksamen. «Bare særskilt eksamen»: faget har ikke ordinær eksamen for elevene, men elever som får standpunktkarakter 1 har rett til særskilt eksamen, også i fag der det vanligvis ikke holdes eksamen (§ 9-38 andre ledd). Hvor mange elever som trekkes ut i hvert trinn og utdanningsprogram står i §§ 9-29 til 9-31.

Forekomster av denne grep-typen: Se <a href="https://data.udir.no/kl06/v201906/trekkordninger">json-array</a>.

###### Eksempel
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/trekkordninger/trekkordning_1
```
Svaret (forkortet, «…» markerer utelatt innhold):
```json
{
  "kode": "trekkordning_1",
  "uri": "http://psi.udir.no/kl06/trekkordning_1",
  "url-data": "https://data.udir.no/kl06/v201906/trekkordninger/trekkordning_1",
  "tittel": [
    {
      "spraak": "default",
      "verdi": "Ingen eksamen"
    },
    "…"
  ],
  "grep-type": "http://psi.udir.no/ontologi/kl06/trekkordning",
  "status": "https://data.udir.no/kl06/v201906/status/status_publisert",
  …
}
```

###### I SPARQL
Grep-typen er `u:trekkordning` (`http://psi.udir.no/ontologi/kl06/trekkordning`). De ti første forekomstene:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?kode ?tittel WHERE {
  ?x a u:trekkordning ;
     u:kode ?kode .
  OPTIONAL { ?x u:tittel ?tittel FILTER(lang(?tittel) = "default") }
} ORDER BY ?kode LIMIT 10
```
Se [Greps SPARQL-tjeneste](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste) for hvordan du kjører spørringen.

###### Attributter, trekkordning

<table>
<tr><th>Attributt</th>
    <th>Type</th>
    <th>Beskrivelse</th>
    <th>Multiplisitet</th>
</tr>

<tr><td>id</td>
    <td>UUID</td>
    <td>Globalt unik identifikator for trekkordningen</td>
    <td>1</td>
</tr>
<tr><td>kode</td>
    <td>String</td>
    <td>Lokalt unik identifikator for trekkordningen</td>
    <td>1</td>
</tr>
<tr><td>url-data</td>
    <td>URI</td>
    <td>Unik URL-basert lenke til detaljert informasjon om trekkordningen</td>
    <td>1</td>
</tr>
<tr><td>uri</td>
    <td>URI</td>
    <td>Unik URL-basert identifikator for trekkordningen</td>
    <td>1</td>
</tr>
<tr><td>tittel</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>trekkordningens tittel</td>
    <td>1..*</td>
</tr>
<tr><td>grep-type</td>
    <td>URI</td>
    <td>Angir typen til "trekkordning"</td>
    <td>1</td>
</tr>
<tr><td>status</td>
    <td>URI</td>
    <td>Angir om trekkordningen er "publisert" (er gjeldende/gyldig) eller "utgått"</td>
    <td>1</td>
</tr>
<tr><td>sist-endret</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td>
    <td>Angir når det sist ble gjort endringer i datagrunnlaget til trekkordningen</td>
    <td>1</td>
</tr>
<tr>
    <td>gyldig-fra</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td>
    <td>Egenskap for trekkordning for å angi fra hvilken dato den er gyldig</td>
    <td>0..1</td>
</tr>
<tr>
    <td>gyldig-til</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td>
    <td>Egenskap for trekkordning for å angi siste dato den er gyldig</td>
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