> - Denne siden er en del av 
>    - [[Mer i dybden]]
>    - [[Liste over alle typene i Grep]]
> - Se også ordliste-oppslag på [[sluttkompetanse]]
> - English version: [[sluttkompetanse|eng_type_sluttkompetanse]]

<a name="sluttkompetanse"></a>
# 1. sluttkompetanse
###### Beskrivelse | Description
- @no kompetanse en elev, lærling eller praksiskandidat oppnår etter endt utdanning: studiekompetanse, yrkeskompetanse, fagbrev eller svennebrev
- @en qualification a pupil, apprentice or practice candidate obtains after graduation: general university admissions certification, vocational qualification, trade or journeyman certificate

Forekomster av denne grep-typen: Se <a href="https://data.udir.no/kl06/v201906/sluttkompetanse">json-array</a>.

###### Eksempel
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/sluttkompetanse/sluttkompetanse_studiekompetanse
```
Svaret (forkortet, «…» markerer utelatt innhold):
```json
{
  "kode": "sluttkompetanse_studiekompetanse",
  "uri": "http://psi.udir.no/kl06/sluttkompetanse_studiekompetanse",
  "url-data": "https://data.udir.no/kl06/v201906/sluttkompetanse/sluttkompetanse_studiekompetanse",
  "beskrivelse": [
    {
      "spraak": "default",
      "verdi": "Studiekompetanse"
    },
    "…"
  ],
  "grep-type": "http://psi.udir.no/ontologi/kl06/sluttkompetanse",
  "status": "https://data.udir.no/kl06/v201906/status/status_publisert",
  "kortform": [
    {
      "spraak": "default",
      "verdi": "Studiekompetanse"
    },
    "…"
  ],
  …
}
```

###### I SPARQL
Grep-typen er `u:sluttkompetanse` (`http://psi.udir.no/ontologi/kl06/sluttkompetanse`). De ti første forekomstene:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?kode ?beskrivelse WHERE {
  ?x a u:sluttkompetanse ;
     u:kode ?kode .
  OPTIONAL { ?x u:beskrivelse ?beskrivelse FILTER(lang(?beskrivelse) = "default") }
} ORDER BY ?kode LIMIT 10
```
Se [Greps SPARQL-tjeneste](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste) for hvordan du kjører spørringen.

###### Attributter, sluttkompetanse

<table>
<tr><th>Attributt</th>
    <th>Type</th>
    <th>Beskrivelse</th>
    <th>Multiplisitet</th>
</tr>

<tr><td>id</td>
    <td>UUID</td>
    <td>Globalt unik identifikator for sluttkompetanse-forekomsten</td>
    <td>1</td>
</tr>
<tr><td>kode</td>
    <td>String</td>
    <td>Lokalt unik identifikator for sluttkompetanse-forekomsten</td>
    <td>1</td>
</tr>
<tr><td>uri</td>
    <td>URI</td>
    <td>Unik URL-basert identifikator for sluttkompetanse-forekomsten</td>
    <td>1</td>
</tr>
<tr><td>url-data</td>
    <td>URI</td>
    <td>Unik URL-basert lenke til detaljert informasjon om sluttkompetanse-forekomsten</td>
    <td>1</td>
</tr>
<tr><td>beskrivelse</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>sluttkompetanse-forekomstens tittel</td>
    <td>1..*</td>
</tr>
<tr><td>kortform</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>sluttkompetanse-forekomstens kortform av tittel</td>
    <td>1..*</td>
</tr>
<tr><td>grep-type</td>
    <td>URI</td>
    <td>Angir typen til "sluttkompetanse"</td>
    <td>1</td>
</tr>
<tr><td>sist-endret</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td>
    <td>Angir når det sist ble gjort endringer i datagrunnlaget til sluttkompetanse-forekomsten</td>
    <td>1</td>
</tr>

<tr><td>gyldig-fra</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td><td>Egenskap for sluttkompetanse for å angi fra hvilken dato den er gyldig</td><td>0..1</td></tr>

<tr><td>gyldig-til</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td><td>Egenskap for sluttkompetanse for å angi siste dato den er gyldig</td><td>0..1</td></tr>

<tr>
    <td>rekkefoelge</td>
    <td>Int</td>
    <td>Angir plass i rekkefølgen når elementet listes sammen med andre av samme type</td>
    <td>1</td>
</tr>
<tr>
    <td>status</td>
    <td>URI</td>
    <td>Angir om sluttkompetanse er "publisert" (er gjeldende/gyldig) eller "utgått"</td>
    <td>1</td>
</tr>
</table>